Welcome to the https-github.com-Maruti-Playwright-Selenium-BDD-Automation-Framework wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📚 Framework Wiki — Home</h1>
<p>Welcome to the official documentation wiki for the <strong>Enterprise QA Automation Framework</strong>.</p>
<p>This wiki is the single source of truth for understanding, using, extending, and maintaining the framework. Whether you are a QA engineer writing your first test or a lead reviewing the architecture, start here.</p>
<hr>
<h2>📖 Wiki Index</h2>

Page | Description | Audience
-- | -- | --
Framework Architecture | How all components interact — engines, layers, and data flow | Tech leads, senior QA, developers
How to Add New Test Cases | Step-by-step guide to adding UI, API, or DB tests | QA engineers, SDETs
Best Practices & Design Patterns | Scalability, clean code, and naming conventions applied | All contributors


<hr>
<h2>🆘 Getting Help</h2>
<ul>
<li>Check the <a href="https://claude.ai/README.md">README</a> for setup and prerequisites first</li>
<li>Review <a href="https://claude.ai/chat/Best-Practices-and-Design-Patterns">Best Practices</a> before raising a PR</li>
<li>Open a GitHub Issue for bugs or feature requests</li>
</ul></body></html><!--EndFragment-->
</body>
</html># 📚 Framework Wiki — Home

Welcome to the official documentation wiki for the **Enterprise QA Automation Framework**.

This wiki is the single source of truth for understanding, using, extending, and maintaining the framework. Whether you are a QA engineer writing your first test or a lead reviewing the architecture, start here.

---

## 📖 Wiki Index

| Page | Description | Audience |
|---|---|---|
| [[Framework Architecture](https://claude.ai/chat/Framework-Architecture)](Framework-Architecture) | How all components interact — engines, layers, and data flow | Tech leads, senior QA, developers |
| [[How to Add New Test Cases](https://claude.ai/chat/How-to-Add-New-Tests)](How-to-Add-New-Tests) | Step-by-step guide to adding UI, API, or DB tests | QA engineers, SDETs |
| [[Best Practices & Design Patterns](https://claude.ai/chat/Best-Practices-and-Design-Patterns)](Best-Practices-and-Design-Patterns) | Scalability, clean code, and naming conventions applied | All contributors |

---

## ⚡ Quick Reference

| Task | Command |
|---|---|
| Run all tests | `mvn clean test` |
| Run API tests only | `mvn clean test -Papi` |
| Run on Firefox | `mvn clean test -Dbrowser=firefox` |
| Run headless | `mvn clean test -Dheadless=true` |
| Generate Allure report | `mvn allure:serve` |
| Start DBs via Docker | `docker-compose up -d` |

---

## 🆘 Getting Help

- Check the [[README](https://claude.ai/README.md)](../README.md) for setup and prerequisites first
- Review [[Best Practices](https://claude.ai/chat/Best-Practices-and-Design-Patterns)](Best-Practices-and-Design-Patterns) before raising a PR
- Open a GitHub Issue for bugs or feature requests
