<div align="center">

# Karthick Udayakumar

### Forward Deployed Engineer · GenAI Engineer · Chennai

15 years in quality engineering. I built 5 AI agents on AWS Bedrock and Lambda for QA teams,<br>
from the problems the teams had, and I now lead GenAI engineering for QA at Cognizant.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-karthickudayakumar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karthickudayakumar)

![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![Amazon OpenSearch](https://img.shields.io/badge/Amazon_OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-111111?style=flat-square)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white)
![GitHub Copilot](https://img.shields.io/badge/GitHub_Copilot-000000?style=flat-square&logo=githubcopilot&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

</div>

---

## At a glance

| 5 | 50% → 75% | ~1 day → under 15 min | ~2 weeks → under 1 hour |
|:---:|:---:|:---:|:---:|
| AI agents built and rolled out to 8 functional teams | Test case accuracy on an agentic QA platform used by about 10 teams | Test case design per PBI, at 85 to 90% accuracy | Regression suite built by the code coverage agent |

## How I build agents

```mermaid
flowchart LR
    ADO[Azure DevOps<br/>via MCP] --> D[Deterministic code]
    D --> L[AWS Lambda API]
    L --> B[AWS Bedrock<br/>reasoning step]
    KB[(Amazon OpenSearch<br/>Bedrock Knowledge Base)] --> B
    B --> L
    L --> D
    D --> O[Output in the team's format<br/>Excel, report, test cases]
```

- **Deterministic code first.** Bedrock is called through a Lambda API only for the reasoning step.
- **Per-call settings.** Model, temperature and output tokens are set per call, with the model picked for each task.
- **Retrieval.** One markdown file per user story and per defect, with only the key metadata, in Amazon OpenSearch.
- **Evaluation.** Rubrics for completeness, correctness, coverage, testability and executability.
- **Rollout.** Build and test, pilot with test leads, release in phases, train every team, present results to the customer.

## The 5 agents · TCS, Jun 2023 to Aug 2026

Built for 8 functional teams on a monthly release of 120 to 130 requirements. The customer approved each agent and rolled it out to other teams. The code ran in a customer account, so it is not public.

| Agent | What it does | Before → after | Scale |
|---|---|---|---|
| **Test case generation** | Reads a PBI, its acceptance criteria and related defects, and writes test cases that QA reviews and uploads to Azure DevOps through an Excel export | About 1 day per PBI → under 15 min, 85 to 90% accuracy | About 100 PBIs a release |
| **PR impact analysis** | Compares the pull request diff to main and reports impact on APIs, database, stored procedures, UI and workflows, suites to run, user-facing changes, breaking changes and questions for dev and PO | 3 hours to 1 day → under 15 min | All 130 PBIs a release |
| **Code coverage** | Reads the repository, database, APIs, service calls, stored procedures and cross-repository impacts, then generates test cases | Regression suite: about 2 weeks → under 1 hour | On demand |
| **API test case generation** | Takes a sample request, response and auth type, generates positive, negative, edge, boundary and exploratory cases, and runs them in a low-code UI | QA validates about 70% of testing in under 1 hour | About 25 PBIs a release |
| **Release reporting** | Reports sprint velocity, bugs, PBI status, blockers, completion and release readiness from Azure DevOps | 1 day → under 10 min | Weekly meeting and on demand |

<details>
<summary><b>Case: getting a team to trust the test case agent</b></summary>
<br>

**Situation.** The team did not trust the first results.<br>
**Action.** Removed PBIs that were not needed, kept only the key fields, wrote one file per PBI and per defect instead of one large file, tuned system rules, output tokens and temperature, and added an Excel export that fits Azure DevOps.<br>
**Result.** Accuracy reached 85 to 90%, and the teams started using it.

</details>

## Now · Cognizant, Manager, GenAI Engineering (Aug 2026 to present)

I review an agentic QA platform used by about 10 teams. Each team built its knowledge base differently, and test case accuracy was low.

- Split user stories, defects and regression suites into five knowledge base files: requirements, workflows, workflow steps, dependencies and business rules. **Test case accuracy went from 50% to 75%.**
- Found the Bedrock system message ignored workflow steps, and added them, which made the steps accurate.
- Recommended an MCP-friendly test case format and a pilot on a few user stories before adding automation to the platform.

## Public repositories

| Repository | Stack | What it is |
|---|---|---|
| [api-automation-framework](https://github.com/Karthick-Udayakumar/api-automation-framework) | Java · RestAssured · TestNG · Allure | Two Maven modules, service layer, environment config, token auth, smoke and regression suites on the public Restful Booker API |
| [ai-locator-studio](https://github.com/Karthick-Udayakumar/ai-locator-studio) | Python · Playwright · Streamlit | Ranks Playwright and Selenium locators on a live page, rejects brittle selectors, exports CSV and JSON. Tests not written yet |
| [typescript-learning-2026](https://github.com/Karthick-Udayakumar/typescript-learning-2026) | TypeScript | TypeScript practice, in progress |

---

<div align="center">

Open to Forward Deployed Engineer and GenAI Engineer roles in Chennai · [LinkedIn](https://www.linkedin.com/in/karthickudayakumar) · [Personal site](https://fde-site-ten.vercel.app)

</div>
