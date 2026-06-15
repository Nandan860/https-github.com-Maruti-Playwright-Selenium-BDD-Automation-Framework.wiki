# ✍️ How to Add New Test Cases

This guide walks through adding a new test from scratch for each of the three test types supported by the framework: **UI**, **API**, and **Database**. Follow the steps in order — each builds on the previous.

---

## Adding a UI Test (End-to-End)

### Step 1 — Write the Feature File

Create a new `.feature` file under `src/test/resources/features/`.

**Naming convention:** `<domain>_<scenario>.feature` — e.g., `account_balance.feature`

```gherkin
@ui @banking
Feature: Account Balance Display

  Background:
    Given the user navigates to the banking portal
    And the user logs in with username "testuser" and password "Pass@123"

  Scenario: Verify account balance is displayed correctly
    When the user navigates to the account summary page
    Then the account balance should be displayed
    And the balance should match the value from the API

  Scenario Outline: Verify balance for multiple account types
    When the user selects account type "<accountType>"
    Then the balance for "<accountType>" should be greater than 0

    Examples:
      | accountType |
      | Savings     |
      | Current     |
      | Credit      |
```

**Rules for feature files:**
- Always add a `@ui` tag — this is how `Hooks.java` knows to initialise a browser
- Add a domain tag (e.g., `@banking`, `@payments`) for selective execution
- Keep steps in plain English; avoid technical language in Gherkin

---

### Step 2 — Create the Page Object

Create a new class in `src/test/java/com/framework/pages/` that extends `BasePage`.

```java
package com.framework.pages;

import com.framework.driver.BasePage;
import org.openqa.selenium.By;

public class AccountSummaryPage extends BasePage {

    // Locators — all private, all in one place
    private static final By BALANCE_LABEL    = By.id("account-balance");
    private static final By ACCOUNT_TYPE_DDL = By.id("account-type-selector");
    private static final By BALANCE_VALUE    = By.cssSelector(".balance-amount");

    public boolean isBalanceDisplayed() {
        return isDisplayed(BALANCE_LABEL);
    }

    public String getBalanceText() {
        return getText(BALANCE_VALUE);
    }

    public void selectAccountType(String type) {
        new org.openqa.selenium.support.ui.Select(
            waitForVisible(ACCOUNT_TYPE_DDL)
        ).selectByVisibleText(type);
    }
}
```

**Rules for Page Objects:**
- One class per screen/component
- All `By` locators are `private static final` at the top of the class
- Methods represent **user actions** or **assertions** — not raw Selenium calls
- Never use `Thread.sleep()` — use the inherited wait helpers from `BasePage`

---

### Step 3 — Write the Step Definitions

Create a new step definition class in `src/test/java/com/framework/steps/`.

```java
package com.framework.steps;

import com.framework.api.ApiClient;
import com.framework.pages.AccountSummaryPage;
import io.cucumber.java.en.*;
import io.restassured.response.Response;

import static org.assertj.core.api.Assertions.assertThat;

public class AccountBalanceSteps {

    private final AccountSummaryPage page = new AccountSummaryPage();
    private final ApiClient api = new ApiClient("api.base.url");

    @When("the user navigates to the account summary page")
    public void navigateToAccountSummary() {
        // Navigation handled by URL or a menu click on the page
        page.goTo(ConfigManager.get("app.url") + "/accounts/summary");
    }

    @Then("the account balance should be displayed")
    public void verifyBalanceDisplayed() {
        assertThat(page.isBalanceDisplayed())
            .as("Account balance label should be visible")
            .isTrue();
    }

    @Then("the balance should match the value from the API")
    public void verifyBalanceMatchesApi() {
        String uiBalance = page.getBalanceText().replace("£", "").trim();
        Response r = api.get("/accounts/balance");
        String apiBalance = r.jsonPath().getString("balance");
        assertThat(uiBalance)
            .as("UI balance should match API balance")
            .isEqualTo(apiBalance);
    }

    @When("the user selects account type {string}")
    public void selectAccountType(String type) {
        page.selectAccountType(type);
    }

    @Then("the balance for {string} should be greater than 0")
    public void verifyBalancePositive(String accountType) {
        String raw = page.getBalanceText().replaceAll("[^0-9.]", "");
        double balance = Double.parseDouble(raw);
        assertThat(balance)
            .as("Balance for " + accountType)
            .isGreaterThan(0.0);
    }
}
```

**Rules for Step Definitions:**
- One step definition class per feature domain — do not mix Payment steps and Account steps in one file
- Step text must exactly match the Gherkin — copy-paste, don't retype
- Instantiate page objects as instance fields, not in `@Before` hooks (Cucumber creates one instance per scenario run)
- Use AssertJ's `.as("description")` on every assertion — it makes failure messages human-readable

---

### Step 4 — Register in testng.xml (if needed)

If you want the new test in a specific suite, add the tag to `src/test/resources/config/testng.xml`:

```xml
<parameter name="cucumber.filter.tags" value="@banking"/>
```

Or run it ad hoc:
```bash
mvn clean test -Dcucumber.filter.tags="@banking"
```

---

## Adding an API Test

No page object needed. Add to an existing steps file or create a new one.

### Step 1 — Feature File

```gherkin
@api @accounts
Feature: Account API Validation

  Scenario: GET account returns 200 with correct content type
    When the user sends a GET request to "/api/v1/accounts/12345"
    Then the response status should be 200
    And the response header "Content-Type" should be "application/json"
    And the response field "accountId" should equal "12345"

  Scenario: POST with invalid body returns 400
    When the user sends a POST request to "/api/v1/accounts" with body:
      """
      { "accountType": "" }
      """
    Then the response status should be 400
    And the response body should contain "accountType is required"
```

All the step definitions for the steps above already exist in `ApiSteps.java` — **you do not need to write new step code** for standard HTTP operations. Just write the feature file.

---

## Adding a Database Validation Test

### Step 1 — Feature File

```gherkin
@db @etl
Feature: ETL Migration Validation — Accounts Table

  Scenario: All account records are migrated from legacy to new platform
    Given the ETL migration for "accounts" has completed
    When the QA engineer compares the accounts table between source and target
    Then no discrepancies should be found
    And the total record count should match between source and target
```

### Step 2 — Step Definitions

```java
package com.framework.steps;

import com.framework.db.DBClient;
import io.cucumber.java.en.*;

import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

public class EtlValidationSteps {

    private List<String> discrepancies;

    @Given("the ETL migration for {string} has completed")
    public void verifyMigrationComplete(String tableName) {
        Object count = DBClient.target().queryScalar(
            "SELECT COUNT(*) FROM " + tableName);
        assertThat(((Number) count).longValue())
            .as("Target table " + tableName + " should have records")
            .isGreaterThan(0);
    }

    @When("the QA engineer compares the accounts table between source and target")
    public void compareAccountsTables() {
        discrepancies = DBClient.source().compareWith(
            DBClient.target(),
            "accounts",
            "account_id",                          // primary key column
            "account_type", "status", "balance"    // columns to compare
        );
    }

    @Then("no discrepancies should be found")
    public void assertNoDiscrepancies() {
        assertThat(discrepancies)
            .as("ETL discrepancies:\n" + String.join("\n", discrepancies))
            .isEmpty();
    }

    @Then("the total record count should match between source and target")
    public void assertRecordCountsMatch() {
        long srcCount = ((Number) DBClient.source()
            .queryScalar("SELECT COUNT(*) FROM accounts")).longValue();
        long tgtCount = ((Number) DBClient.target()
            .queryScalar("SELECT COUNT(*) FROM accounts")).longValue();
        assertThat(tgtCount)
            .as("Target account count should match source")
            .isEqualTo(srcCount);
    }
}
```

---

## Checklist Before Raising a PR

- [ ] Feature file uses correct tags (`@ui`, `@api`, `@db`)
- [ ] Page object extends `BasePage` and uses only inherited wait methods
- [ ] All `By` locators are `private static final` in the page class
- [ ] Step definition class has one domain responsibility
- [ ] Every `assertThat()` call has an `.as("description")`
- [ ] No `Thread.sleep()` anywhere
- [ ] No hardcoded URLs, credentials, or test data — all in config or Excel
- [ ] Ran locally and passed before pushing