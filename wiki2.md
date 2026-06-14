<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏗️ Framework Architecture</h1>
<h2>Overview</h2>
<p>This framework is built around a <strong>layered, engine-agnostic architecture</strong>. Each layer has a single responsibility. Layers communicate downward only — a step definition calls a page object, which calls the driver abstraction, which calls the actual browser or API. No layer skips another.</p>
<pre><code>┌─────────────────────────────────────────────────────────┐
│                   FEATURE FILES (.feature)               │  ← Business language (Gherkin)
│           Written by QA / BA — no Java required         │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────┐
│              STEP DEFINITIONS  (steps/)                  │  ← Glue layer
│    Maps Gherkin sentences to Java method calls          │
│    One class per feature domain (Login, Payment, API…)  │
└──────┬─────────────────┬──────────────────┬─────────────┘
       │                 │                  │
┌──────▼──────┐  ┌───────▼──────┐  ┌───────▼──────────────┐
│  PAGE OBJECTS│  │  API CLIENT  │  │     DB CLIENT         │
│  (pages/)   │  │  (ApiClient) │  │   (DBClient)          │
│  BasePage   │  │  REST Assured│  │   HikariCP + JDBC     │
└──────┬──────┘  └──────────────┘  └───────────────────────┘
       │
┌──────▼──────────────────────────────────────────────────┐
│                  DRIVER FACTORY                          │  ← Engine abstraction
│    DriverFactory.init()  →  thread-local storage        │
│    Selenium WebDriver  OR  Playwright Page              │
└──────┬──────────────────────────┬───────────────────────┘
       │                          │
┌──────▼──────┐          ┌────────▼────────┐
│  SELENIUM   │          │   PLAYWRIGHT    │
│  Chrome     │          │   Chromium      │
│  Firefox    │          │   WebKit        │
│  Edge       │          │   Firefox-PW    │
│  Remote Grid│          └─────────────────┘
└─────────────┘

┌─────────────────────────────────────────────────────────┐
│                  CROSS-CUTTING CONCERNS                  │
│  ConfigManager · RetryAnalyzer · ScreenshotUtil         │
│  ExcelReader · BrokenLinkChecker · Log4j2 · Allure      │
└─────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Component Breakdown</h2>
<h3>1. ConfigManager</h3>
<p><strong>Location:</strong> <code>src/main/java/com/framework/config/ConfigManager.java</code></p>
<p>The single source of truth for all configuration. It resolves values in this priority order:</p>
<pre><code>System Property (-Dbrowser=firefox)
        ↓
Environment Variable (BROWSER=firefox)
        ↓
Properties file (config/dev.properties)
        ↓
Hardcoded default
</code></pre>
<p>This makes the framework equally runnable from a developer's IDE, the command line, and a GitHub Actions pipeline without changing any code.</p>
<hr>
<h3>2. DriverFactory</h3>
<p><strong>Location:</strong> <code>src/main/java/com/framework/driver/DriverFactory.java</code></p>
<p>Manages browser lifecycle. Key decisions made here:</p>
<ul>
<li><strong>Thread-local storage</strong> (<code>ThreadLocal&lt;WebDriver&gt;</code>) ensures each parallel test thread gets its own independent browser instance — no shared state, no flakiness from cross-thread interference.</li>
<li><strong>Engine switch</strong> is resolved from config at runtime. The rest of the framework doesn't know or care which engine is running.</li>
<li><strong>Playwright</strong> is initialised as a full stack: <code>Playwright → Browser → BrowserContext → Page</code>. This allows cookie isolation, download handling, and multi-tab scenarios per thread.</li>
</ul>
<pre><code>DriverFactory.init()
    ├── engine=selenium → ChromeDriver / FirefoxDriver / EdgeDriver / RemoteWebDriver
    └── engine=playwright → Playwright → Browser (Chromium/WebKit/Firefox) → BrowserContext → Page
</code></pre>
<hr>
<h3>3. BasePage</h3>
<p><strong>Location:</strong> <code>src/main/java/com/framework/driver/BasePage.java</code></p>
<p>All Page Object classes extend <code>BasePage</code>. It provides:</p>
<ul>
<li>Explicit wait wrappers (<code>waitForVisible</code>, <code>waitForClickable</code>)</li>
<li>Safe interaction methods (<code>click</code>, <code>type</code>, <code>getText</code>)</li>
<li>Screenshot capability</li>
</ul>
<p><strong>Why explicit waits only?</strong> Implicit waits interact badly with <code>ExpectedConditions</code> and can mask real timing issues. All waits here are explicit and intentional.</p>
<hr>
<h3>4. ApiClient</h3>
<p><strong>Location:</strong> <code>src/main/java/com/framework/api/ApiClient.java</code></p>
<p>A thin REST Assured wrapper. Design decisions:</p>
<ul>
<li>Each <code>ApiClient</code> instance is scoped to <strong>one base URL</strong> — for multi-service architectures, create multiple instances.</li>
<li>The <code>RequestSpecification</code> is built once in the constructor and reused — no repeated configuration per call.</li>
<li><code>assertStatus()</code> gives a clean failure message including the response body, removing guesswork when a test fails.</li>
</ul>
<hr>
<h3>5. DBClient</h3>
<p><strong>Location:</strong> <code>src/main/java/com/framework/db/DBClient.java</code></p>
<p>Two singleton instances — <code>DBClient.source()</code> and <code>DBClient.target()</code> — each backed by a separate HikariCP pool. Key features:</p>
<ul>
<li><strong><code>query()</code></strong> returns <code>List&lt;Map&lt;String, Object&gt;&gt;</code> — each row is a column-name-to-value map. No ORM overhead; works for any schema.</li>
<li><strong><code>compareWith()</code></strong> performs a full table diff between source and target databases, returning human-readable discrepancy strings. Ideal for ETL/migration validation.</li>
<li>Pools are lazily initialised — the DB connection is only established when a DB test actually runs.</li>
</ul>
<hr>
<h3>6. Cross-Cutting Utilities</h3>

Utility | Responsibility
-- | --
RetryAnalyzer | Determines whether a failed test should be retried
RetryListener | Automatically wires RetryAnalyzer to every test via TestNG annotation transformer
ScreenshotUtil | Captures screenshot from either Selenium or Playwright and attaches it to Allure
ExcelReader | Reads .xlsx test data sheets as List<Map<String, String>>
BrokenLinkChecker | Concurrently checks all page links and images via HTTP HEAD requests


<hr>
<h2>Data Flow: End-to-End Payment Test</h2>
<p>To make the architecture concrete, here is the exact call chain for a credit card payment test:</p>
<pre><code>Feature file: "When the user submits a payment of £500 to ACME using card 4111..."
       ↓
CreditCardSteps.submitPayment()
       ↓
CreditCardPage.enterCardNumber() → BasePage.type(By.id("card-number"), "4111...")
       ↓
DriverFactory.getDriver().findElement(...).sendKeys(...)   [Selenium]
OR
DriverFactory.getPage().fill("#card-number", "4111...")    [Playwright]
       ↓
CreditCardSteps: then validates via ApiClient.get("/transactions/{ref}")
       ↓
REST Assured → HTTP GET → parse JSON → assertThat(status).isEqualTo("COMPLETED")
</code></pre>
<hr>
<h2>Parallel Execution Model</h2>
<p>TestNG controls thread count via <code>testng.xml</code> <code>parallel="methods"</code> and <code>thread-count</code>. Each thread:</p>
<ol>
<li>Gets its own browser via <code>ThreadLocal</code> in <code>DriverFactory</code></li>
<li>Gets its own Cucumber scenario context</li>
<li>Reports independently to Allure</li>
</ol>
<p>No <code>synchronized</code> blocks needed in test code — the ThreadLocal pattern handles isolation completely.</p>
<hr>
<h2>CI/CD Integration (GitHub Actions)</h2>
<pre><code>Push / PR to main
       ↓
GitHub Actions triggers workflow
       ↓
Matrix strategy: [chrome, firefox, edge] × [ubuntu, windows, macos]
       ↓
docker-compose up (PostgreSQL source + target)
       ↓
mvn clean test -Dheadless=true -Dbrowser=${{ matrix.browser }}
       ↓
Allure results uploaded as artifact
       ↓
(Optional) Allure GitHub Pages deployment
</code></pre></body></html><!--EndFragment-->
</body>
</html>