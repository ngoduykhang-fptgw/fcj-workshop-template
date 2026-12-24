---
title: "Project Proposal"
date: 2026-12-24
weight: 2
chapter: false
pre: "<b> 2. </b>"
---

# Project Proposal: FabricAdvisor AI

## An AI-Powered Fabric Recommendation and Clothing Pattern Advisor for Vietnamese Users

## 1. Executive Summary

FabricAdvisor AI is a serverless web application designed to help Vietnamese shoppers and small fashion businesses choose suitable fabrics based on their needs.

Users can describe their requirements in natural Vietnamese, for example: "Mình muốn mua vải để may áo đi làm mùa hè, mặc thoáng mát, giá dưới 200 nghìn" (I want to buy fabric for a breathable summer office shirt, with a budget under VND 200,000).

The system extracts user intent, constraints, and preferences, ranks a catalog of fabrics, explains its recommendations in Vietnamese, and displays clothing pattern examples matching the detected garment type, such as shirts or pants.

The project uses a static web frontend and a Java 21 backend. Its proposed AWS architecture includes Amazon S3 and Amazon CloudFront for website hosting and content delivery, Amazon API Gateway and AWS Lambda for API processing, Amazon DynamoDB for the fabric catalog, AWS Secrets Manager for API key management, and Amazon CloudWatch for monitoring.

The project targets an MVP with an estimated implementation period of 10 weeks based on the current work plan. The initial target cloud budget is approximately USD 10 per month, with a budget alert threshold of USD 20 per month. These figures are preliminary estimates and must be verified using AWS Pricing Calculator before actual deployment.

## 2. What's the Problem?

### a. What's the Problem?

Most people who buy fabric or commission clothing in Vietnam are unfamiliar with technical textile terminology. They usually describe their needs in everyday language, such as "breathable fabric", "wrinkle-resistant", "fabric for office trousers", or "under VND 200,000".

However, existing fabric catalogs are often organized using supplier terminology, price lists, or information available at individual physical stores. As a result, customers have to visit multiple shops, ask staff for assistance, and compare products manually.

Small tailoring businesses and fabric shops also face difficulties translating customer descriptions into a short, relevant, and explainable list of suitable fabrics.

There is currently a lack of simple tools that can understand Vietnamese requests, simultaneously apply price and garment constraints, and explain why each recommended fabric is suitable.

Beyond the textile industry, this approach also has potential applications in industries with complex product catalogs or technical data, such as pharmaceuticals and technical equipment. The system could help non-technical staff search internal databases using natural language, provided that the data and validation processes are appropriately designed for each industry.

### b. The Solution

FabricAdvisor AI provides a single Vietnamese-language input interface. Behind this interface is a three-stage processing pipeline.

**Stage 1 – Intent Extraction**

The system sends the user's sentence to a Large Language Model (LLM), together with a curated Vietnamese keyword catalog.

The model identifies important phrases in the request. The Java backend maps these phrases to canonical IDs, including fabric types, garment types, occasions, seasons, and fabric characteristics.

The system then parses Vietnamese price expressions, validates the output against a JSON Schema, and applies business rules such as negation handling, duplicate removal, advice-type classification, and price validation.

**Stage 2 – Fabric Search and Ranking**

The system filters the fabric catalog based on required tags, excluded characteristics, and the user's budget.

Suitable fabrics are scored using the following ranking mechanism:

- 10 points for each matching required tag.
- 3 points for each matching preferred tag.
- Up to 5 points based on price closeness.
- Up to 3 points based on price-level classification.

The system then selects up to five highest-ranking results, together with criterion-level scores and explanatory notes.

**Stage 3 – Analysis**

Only the top five results and the original user request are sent to the LLM to generate a short explanation in Vietnamese.

Limiting the input data helps reduce token consumption and processing latency. If the generated response fails validation, the Java backend uses a deterministic fallback explanation based on predefined rules.

The frontend displays up to five ranked fabrics, prices in VND per meter, ranking scores, Vietnamese explanations, and clothing pattern images matching the detected garment type.

A "Buy Fabric Here" section is also included to display links to relevant fabric shops or suppliers. These links may support affiliate marketing when suitable partners and programs are available.

In future development phases, the website may integrate advertisements as an additional revenue source. Advertising should be implemented carefully to avoid significantly affecting the user experience.

### c. Benefits and Return on Investment

**For customers:**

- Save time when researching and comparing different fabrics.
- Describe requirements in everyday Vietnamese without needing technical textile knowledge.
- Receive ranked recommendations with clear explanations.
- Easily explore clothing patterns and find relevant fabric suppliers.

**For fabric shops and tailoring businesses:**

- Reduce time spent on basic customer consultations.
- Help translate customer requirements into suitable product recommendations.
- Create additional channels for product promotion and customer acquisition.

**For the business model:**

FabricAdvisor AI may develop revenue streams through advertising, affiliate marketing, and partnerships with fabric suppliers.

The serverless architecture helps minimize the cost of continuously running servers. However, actual operating costs still depend on traffic volume, Lambda execution time, storage, data transfer, and the number of LLM API requests. Therefore, ROI should be evaluated after real operational data becomes available.

## 3. Solution Architecture

### a. AWS Services Used

**Amazon S3**

Hosts the static frontend, including HTML, CSS, JavaScript, fabric images, and clothing pattern images. It can also store application build artifacts.

**Amazon CloudFront**

Provides CDN distribution, HTTPS support, and caching for the S3-hosted website and API domain.

**Amazon API Gateway – HTTP API**

Provides the public `POST /api/extract` endpoint, receives frontend requests, supports request throttling, and enables request logging.

**AWS Lambda – Java 21**

Runs the three-stage FabricAdvisor AI processing pipeline and fabric ranking logic. Lambda is selected instead of a continuously running server to minimize costs when there are no requests.

**Amazon ECR**

Stores the container image used to package the Java backend and deploy it to AWS Lambda.

**Amazon DynamoDB**

Stores fabric records and their associated tags. DynamoDB is intended to replace the local SQLite database in the AWS deployment, using On-Demand Capacity.

**AWS Secrets Manager / AWS Systems Manager Parameter Store**

Stores the LLM API key (DeepSeek) and application configuration. Secret keys must never be exposed to the browser or frontend.

**Amazon CloudWatch**

Collects logs and metrics and provides monitoring alarms for error rates, latency, and Lambda throttling.

**Optional Services – Phase 2**

- **Amazon Bedrock:** May be considered as an alternative LLM provider to support processing within the AWS ecosystem.
- **AWS WAF:** Adds application protection and helps control or limit abnormal requests.
- **Amazon Cognito:** Manages seller and administrator accounts.
- **Amazon Route 53:** Manages a custom domain.

The availability of AWS Free Tier benefits, eligibility conditions, and potential charges for each service must be checked against the current policies and deployment region before use.

### b. Component Design

**1. Browser – S3 and CloudFront**

Users enter a Vietnamese request through the web interface. The frontend sends structured JSON data `{ sentence, analyze }` to the `POST /api/extract` endpoint.

The frontend receives the response and displays ranked fabrics, analysis, clothing patterns, and shop links. API keys are never stored or transmitted directly to the browser.

**2. API Gateway and Lambda**

API Gateway receives the request and forwards it to AWS Lambda. Lambda runs the Java backend packaged as a container image stored in ECR.

The backend handles CORS and returns a JSON envelope containing `extraction`, `search`, and `analysis`.

**3. Stage 1 – Intent Extraction**

The backend builds a prompt using `extract-intent.txt` and the keyword catalog. It then calls the LLM, maps uncommon phrases to canonical catalog entries, validates the JSON Schema, and applies rules for negation, duplicates, advice types, and price parsing.

The output includes intent, preferences, constraints, and `unmapped_terms` to record phrases that could not be mapped.

**4. Stage 2 – Fabric Search**

The system loads the fabric catalog from DynamoDB and removes fabrics with excluded tags or prices outside the user's budget.

The `FabricRanker` component scores the remaining fabrics and returns up to five suitable results, including criterion-level scores and notes.

**5. Stage 3 – Result Analysis**

Only the top-five result facts and the original user sentence are sent to the LLM to generate a Vietnamese explanation.

If the generated response fails validation, the Java backend uses a deterministic fallback explanation.

**6. External LLM Provider**

The current implementation uses the DeepSeek API through an HTTPS connection from the backend. The API key is read from environment variables populated by Secrets Manager.

In the development environment, a locally running `llama-server` can be used for testing without calling an external LLM service.

**7. Data Layer**

DynamoDB is intended to use tables for fabric records and fabric tags, including the following fields:

- Fabric table: `id`, `name`, `price_per_meter`, `fabric_type`.
- Fabric tag table: `fabric_id`, `group`, `tag`.

Initial data from `fabrics.csv` will be imported into DynamoDB through a setup script.

## 4. Technical Implementation

The backend is developed using Java 21 and Maven. The main libraries include:

- **Jackson:** JSON processing.
- **networknt json-schema-validator:** Validation of JSON structure and output.
- **SQLite JDBC:** Used in the local development environment.

The source code is organized into the following main packages:

- `service`: Includes `IntentExtractor`, `PhraseTranslator`, `RankingAnalyzer`, and `ResultRules`.
- `search`: Includes `FabricCsv`, `SqliteFabricStore`, `FabricRanker`, and `FabricSearch`.
- `catalog`: Manages `KeywordCatalog`.
- `ai`: Includes `LlamaCppLanguageModel` and `DeepSeekLanguageModel`.
- `cli`: Handles command-line execution and communication.

The output is organized into a JSON envelope with the following statuses: `ok`, `needs_clarification`, `out_of_scope`, and `failed`, together with result, message, mappings, search, and analysis fields.

The program is designed to output strict JSON through standard output, while diagnostic information is sent to standard error.

According to the supplied technical documentation for the current project version, the system has 180 automated JUnit tests. These tests use scripted model responses, allowing them to run offline without making actual LLM calls.

The frontend is developed using plain HTML, CSS, and JavaScript, with locally stored images. During development, a Node.js server runs at `localhost:3000`, serves the static frontend files, and exposes `/api/extract` by invoking the Java CLI.

For AWS deployment, the backend is intended to be packaged as a container image or shaded JAR and deployed to Lambda using AWS SAM or AWS CDK.

Environment variables such as the LLM provider, model, and timeout will be configured in Lambda. DynamoDB access will use the AWS SDK for Java v2 and an IAM execution role.

The CI workflow can run `mvn test` and deploy through SAM whenever source code is updated and pushed to Git.

## 5. Timeline & Milestones

The proposed implementation plan consists of 10 weeks:

| Week | Main Activities | Expected Milestones |
|---|---|---|
| Week 1 | Find and establish the project team. | Form the team and understand each member's skill set. |
| Week 2 | Select the project topic and write the proposal. | Complete the proposal. |
| Week 3 | Develop a detailed plan and distribute tasks. | Each member understands their responsibilities and the project timeline. |
| Week 4 | Research assigned project components. | Continue research and information gathering. |
| Week 5 | Continue research and prepare technical materials. | Complete initial research activities. |
| Week 6 | Start developing the AI backend and frontend. | Complete basic components. |
| Week 7 | Fix bugs and test individual components. | Continue improving developed components. |
| Week 8 | Connect components and perform integration testing. | Application runs successfully in the local environment. |
| Week 9 | Deploy the application. | Complete deployment within the project scope. |
| Week 10 | Prepare documentation and finalize the project. | Complete documentation and remaining deliverables. |

**Development Task Allocation:**

- **Phat:** Design the initial frontend using Figma and gather requirements. Later, complete the frontend and collect feedback.
- **Ben:** Research AWS services and tools; collaborate on completing the backend and database.
- **Hoang:** Research AI testing scripts and test AI outputs during development and integration.
- **Khang:** Create the first draft of the AI prompt system and complete the prompt list and output fields.
- **Phuc:** Develop the backend and AI controller; collaborate on completing the backend, database, and AI components.

## 6. Budget Estimation

### a. Infrastructure Costs

The initial estimate is based on a demo workload of approximately 3,000 searches per month in the AWS `ap-southeast-1` region.

The following figures are preliminary reference estimates from the original proposal, not confirmed quotations. Actual costs depend on configuration, usage, Free Tier eligibility, and service prices at the time of deployment.

| Service | Usage Assumption | Estimated Monthly Cost |
|---|---|---:|
| Amazon S3 | 1 GB of static files and image storage. | ~USD 0.05 |
| Amazon CloudFront | A few GB of data transfer. | ~USD 1.00 |
| Amazon API Gateway HTTP API | 3,000 requests. | ~USD 0.01 |
| AWS Lambda | 1,024 MB, 5-second average execution, 3,000 invocations. | May fit within free allowances; otherwise approximately USD 0.25 under the original assumptions. |
| Amazon ECR | 1 GB of container image storage. | ~USD 0.10 |
| Amazon DynamoDB | On-Demand, under 1 GB of data and low traffic. | ~USD 0.10–0.50 |
| AWS Secrets Manager | One secret. | ~USD 0.40 |
| Amazon CloudWatch | Approximately 1 GB of logs and a few alarms. | ~USD 0.50–1.00 |
| DeepSeek API | Two calls per search, approximately 2,500 input tokens and 500 output tokens per call. | ~USD 3–6 under the original assumptions. |
| Domain name | Optional, approximately USD 12 per year. | Not included in the fixed monthly cost. |

The initial target total is estimated at approximately **USD 6–10 per month** for the demo environment. The project sets a budget alert threshold of **USD 20 per month** to monitor and control spending.

During development, a locally running `llama-server` can be used to reduce external LLM API costs.

Before deployment, all costs should be rechecked using AWS Pricing Calculator, particularly CloudFront data transfer, Lambda, API Gateway, DynamoDB, CloudWatch, ECR, Secrets Manager, and the LLM provider's API. AWS Free Tier benefits should not be assumed to cover every service automatically.

## 7. Risk Assessment

FabricAdvisor AI may face risks related to AI accuracy, data quality, security, and scalability.

### a. Risk Matrix

**1. Inaccurate AI Responses (Hallucination)**

The AI model may misinterpret user requests or generate inaccurate responses when the available dataset does not contain sufficient information or relevant examples. This may lead to incorrect classifications or errors in certain parts of the generated results.

**2. Attacks and Data Theft**

Attackers may use phishing techniques or exploit security weaknesses to attempt unauthorized access to data and sensitive information.

**3. Incomplete or Unstandardized Data**

The fabric catalog may lack certain fabric types, characteristics, or keywords used by real customers. This can reduce search accuracy.

### b. Mitigation Strategies

**AI Output Validation:**

During system evaluation and improvement, AI-generated results are compared against the actual dataset to assess accuracy.

When the AI cannot classify a keyword or find a corresponding entry in the catalog, the system records the phrase for further review and processing.

If the AI cannot classify an important keyword, the system refuses to provide an unsupported result and asks the user to re-enter or clarify the request.

**Architecture and Data Access Control:**

The website is designed with a separation between the AI model and the database. The AI is responsible only for analyzing user requests and returning structured keywords, while the Java backend handles database queries and result ranking.

Under this design, the AI is not granted direct database access. This helps limit the potential impact if the model produces incorrect outputs or behaves unexpectedly.

**Data Quality Management:**

Unrecognized keywords and incorrect classifications are recorded. A tester reviews these cases, identifies classification errors, and updates the catalog when necessary.

This iterative testing and improvement process helps gradually reduce classification errors and increase system reliability as the dataset grows.

**Security Measures:**

API keys are stored on the backend using Secrets Manager or Parameter Store and are never exposed to the frontend. AWS service access is controlled through IAM roles. Appropriate request controls, authentication, and monitoring should also be applied during production deployment.

## 8. Expected Outcomes

### a. Technical Improvements

**Improved AI Accuracy**

Comparing AI-generated results