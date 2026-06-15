<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🎯 Best Practices &amp; Design Patterns Applied</h1>
<p>This page explains the engineering decisions behind the framework, why each pattern was chosen, and the rules that keep the codebase scalable and maintainable as it grows.</p>
<hr>
<h2>Design Patterns in Use</h2>
<h3>1. Page Object Model (POM)</h3>
<p><strong>What it is:</strong> Each application screen is represented by a dedicated Java class. Test logic never contains raw locators or direct Selenium calls.</p>
<p><strong>Why it matters:</strong> When a UI element changes — and it always does — you update one locator in one class. Not thirty tests.</p>
<pre><code>✅  page.submitPayment()                          // Clear intent, single responsibility
❌  driver.findElement(By.id("submit")).click()   // Fragile, duplicated, not reusable
</code></pre>
<p><strong>Rule:</strong> If you write <code>driver.findElement()</code> in a step definition, it belongs in a page object instead.</p>
<hr>
<h3>2. Factory Pattern — DriverFactory</h3>
<p><strong>What it is:</strong> A centralised factory creates and manages browser/engine instances. Callers never instantiate <code>ChromeDriver</code> or <code>Playwright.create()</code> directly.</p>
<p><strong>Why it matters:</strong> Adding a new browser or switching from Selenium to Playwright in the future is a one-file change. Tests are completely decoupled from the engine.</p>
<pre><code>✅  DriverFactory.init()   →  DriverFactory.getDriver()
❌  new ChromeDriver(options)  // hardcoded engine, not thread-safe, not configurable
</code></pre>
<hr>
<h3>3. Singleton Pattern — ConfigManager &amp; DBClient</h3>
<p><strong>What it is:</strong> One instance per JVM for configuration loading and database connection pools.</p>
<p><strong>Why it matters:</strong> <code>ConfigManager</code> reads properties files once at startup — not on every test. <code>DBClient</code> maintains a warm connection pool — not a new connection per query.</p>
<pre><code class="language-java">// ConfigManager — static utility, no instantiation needed
String browser = ConfigManager.get("browser", "chrome");

// DBClient — lazy singleton, pool initialised once
DBClient.source().query("SELECT * FROM accounts WHERE id = ?", id);
</code></pre>
<hr>
<h3>4. Thread-Local Pattern — Parallel Safety</h3>
<p><strong>What it is:</strong> Each thread gets its own driver, page, and browser context stored in <code>ThreadLocal</code>.</p>
<p><strong>Why it matters:</strong> In a parallel run with 4 threads, 4 browsers run simultaneously. Without ThreadLocal, threads would share a driver and corrupt each other's tests.</p>
<pre><code class="language-java">// DriverFactory.java — each thread has its own isolated instance
private static final ThreadLocal&lt;WebDriver&gt; driverTL = new ThreadLocal&lt;&gt;();
</code></pre>
<p><strong>Rule:</strong> Never store test state (driver, page, response) in a static field. Use <code>ThreadLocal</code> or Cucumber's <code>ScenarioContext</code>.</p>
<hr>
<h3>5. Strategy Pattern — Dual Automation Engine</h3>
<p><strong>What it is:</strong> The <code>engine</code> config property selects the automation strategy at runtime. The rest of the framework is unaware of which strategy is active.</p>
<p><strong>Why it matters:</strong> Selenium is mature and grid-compatible. Playwright has native WebKit support. Both are valid choices for different scenarios. This framework supports both without code duplication.</p>
<hr>
<h2>Code Quality Rules</h2>
<h3>Naming Conventions</h3>

Element | Convention | Example
-- | -- | --
Feature files | snake_case.feature | credit_card_payment.feature
Page Object classes | PascalCase + Page | CreditCardPage.java
Step Definition classes | PascalCase + Steps | CreditCardSteps.java
Test methods | camelCase, descriptive verb | verifyPaymentConfirmationIsDisplayed()
Locators | UPPER_SNAKE_CASE, private static final | SUBMIT_BUTTON
Config keys | dot.notation | api.base.url

</body></html><!--EndFragment-->
</body>
</html>