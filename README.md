# Karthick Udayakumar

Forward Deployed Engineer / GenAI Engineer, Chennai

15 years in quality engineering. I built 5 AI agents on AWS Bedrock and Lambda for QA teams, from the problems the teams had, and I now lead GenAI engineering for QA at Cognizant.

## How I build agents

- Deterministic code first. It calls Bedrock through a Lambda API only for the reasoning step, and writes the output in the format the team needs.
- Model, temperature and output tokens are set per call, and I pick the model that fits each task.
- Retrieval uses Amazon OpenSearch through Bedrock Knowledge Bases. One markdown file per user story and per defect, with only the key metadata kept.
- Azure DevOps MCP reads PBIs, defects, acceptance criteria, pull requests and the diff between main and the PR branch.
- GitHub Copilot is my code assistant, with copilot instructions and skills.
- I evaluate agent output with rubrics: completeness, correctness, coverage, testability and executability.
- Rollout: build and test, pilot with test leads and volunteers, take feedback and release in phases, train every team, then present results and accuracy to the customer.

## The 5 agents (TCS, Jun 2023 to Aug 2026)

Built for 8 functional teams on a monthly release of 120 to 130 requirements. The customer approved each agent and rolled it out to other teams. The code ran in a customer account, so it is not public.

**Test case generation.** Reads a PBI, its acceptance criteria and related defects, and writes test cases that QA reviews and uploads to Azure DevOps through an Excel export. Manual design took about 1 day per PBI. It now takes under 15 minutes, at 85 to 90% accuracy. About 100 PBIs a release use it.

**PR impact analysis.** Takes a PBI and compares the pull request diff to main. It reports the impact on APIs, database, stored procedures, UI and workflows, which regression and smoke suites to run, what changed for users, breaking changes, and questions for the developer and product owner. Manual analysis took 3 hours to 1 day. It now takes under 15 minutes. All 130 PBIs a release use it.

**Code coverage.** Reads the repository, database, APIs, service-to-service calls, stored procedures and cross-repository impacts, then generates test cases. For apps with little or no regression suite, it builds one in under 1 hour. That took about 2 weeks by hand. It runs on demand.

**API test case generation.** Takes a sample request and response plus the auth type, and generates positive, negative, edge, boundary and exploratory cases from my rules. It runs them in a low-code UI and shows pass or fail with the responses. QA can validate about 70% of testing in under 1 hour. About 25 PBIs a release use it.

**Release reporting.** Connects to Azure DevOps and reports sprint velocity, open and closed bugs, done and ready-to-test PBIs, blockers, completion percentage and release readiness against the planned features. The manual PowerPoint took 1 day. It now takes under 10 minutes, for the weekly meeting and on demand.

## Case: getting a team to trust the test case agent

The team did not trust the first results. I removed PBIs that were not needed, kept only the key fields, wrote one file per PBI and per defect instead of one large file, and tuned the system rules, output tokens and temperature. I also added an Excel export that fits Azure DevOps. Accuracy reached 85 to 90%, and the teams started using it.

## Now: Cognizant, Manager, GenAI Engineering (Aug 2026 to present)

I review an agentic QA platform used by about 10 teams. Each team had built its knowledge base differently, and test case accuracy was low. I analysed user stories, defects and regression suites, wrote a prompt that splits them into five files (requirements, workflows, workflow steps, dependencies and business rules), and used those as the knowledge base. Test case accuracy went from 50% to 75%. Finding that the Bedrock system message ignored workflow steps, and adding them, made the steps accurate. I also recommended converting test cases to an MCP-friendly format and piloting on a few user stories first, because the automation agent was not yet producing reliable scripts.

## Public repositories

- [api-automation-framework](https://github.com/Karthick-Udayakumar/api-automation-framework): Java, RestAssured, TestNG and Allure. Two Maven modules, a service layer, environment-driven config, token auth, smoke and regression suites. The sample suite runs against the public Restful Booker API.
- [ai-locator-studio](https://github.com/Karthick-Udayakumar/ai-locator-studio): Python, Playwright and Streamlit. Reads a live page, ranks Playwright and Selenium locators, rejects brittle selectors, checks each against the page and exports CSV and JSON. Tests are not written yet.
- [typescript-learning-2026](https://github.com/Karthick-Udayakumar/typescript-learning-2026): TypeScript practice, in progress.

## Skills

AWS Bedrock, AWS Lambda, RAG on Amazon OpenSearch, Model Context Protocol, Azure DevOps, GitHub Copilot, prompt engineering, rubric-based evaluation, TypeScript, Java, Selenium, Playwright.

## Contact

[LinkedIn](https://www.linkedin.com/in/karthickudayakumar)
