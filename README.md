# Awesome Azure AI / Dynamics 365 / Security

[日本語版はこちら / Japanese](README.ja.md)

A curated list of learning and practical resources for Microsoft Azure AI, Dynamics 365, Power Platform, Identity, and Security.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [Azure AI / OpenAI / Machine Learning](#azure-ai--openai--machine-learning)
- [Dynamics 365 / Power Platform](#dynamics-365--power-platform)
- [Security / Identity / Governance](#security--identity--governance)
- [SDK / Samples / Tools](#sdk--samples--tools)
- [Architecture / Cloud Adoption](#architecture--cloud-adoption)
- [Learning Resources](#learning-resources)
- [Japanese Communities](#japanese-communities)
- [Production Checklist](#production-checklist)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

## Azure AI / OpenAI / Machine Learning

Official resources for AI, generative AI, and machine learning on Azure.

### Official Documentation

- [Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/) — Building, evaluating, and operating AI apps and agents (consolidates the former Azure AI Foundry, Azure AI services, and Azure OpenAI documentation)
- [Azure Machine Learning](https://learn.microsoft.com/en-us/azure/machine-learning/) — Developing and operating machine learning models
- [Foundry Local](https://learn.microsoft.com/en-us/azure/foundry-local/) — On-device AI runtime for running models locally on Windows, macOS, and Linux (OpenAI-compatible API; generally available since April 2026)
- [Azure AI Search](https://learn.microsoft.com/en-us/azure/search/) — Search service that can be used for retrieval-augmented generation (RAG)
- [Responsible AI](https://learn.microsoft.com/en-us/azure/foundry/responsible-use-of-ai-overview) — Responsible AI in Microsoft Foundry

### GitHub / Samples

- [Azure-Samples](https://github.com/Azure-Samples) — Official collection of Azure samples
- [azure-ai-docs](https://github.com/MicrosoftDocs/azure-ai-docs) ![](https://shvyac.github.io/b/MicrosoftDocs/azure-ai-docs.svg) — Azure AI documentation
- [azureml-examples](https://github.com/Azure/azureml-examples) ![](https://shvyac.github.io/b/Azure/azureml-examples.svg) — Azure Machine Learning samples
- [foundry-samples](https://github.com/microsoft-foundry/foundry-samples) ![](https://shvyac.github.io/b/microsoft-foundry/foundry-samples.svg) — Microsoft Foundry samples
- [Azure-Samples/openai](https://github.com/Azure-Samples/openai) ![](https://shvyac.github.io/b/Azure-Samples/openai.svg) — Azure OpenAI samples
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) ![](https://shvyac.github.io/b/microsoft/agent-framework.svg) — Open-source agent development framework for .NET and Python, succeeding Semantic Kernel and AutoGen (1.0 generally available in April 2026; Python releases up to 1.29; supports multi-agent workflows and MCP)
- [azure-skills](https://github.com/microsoft/azure-skills) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/microsoft/azure-skills.svg) — Official agent plugin providing skills for various Azure scenarios and MCP server configurations

## Dynamics 365 / Power Platform

Resources for business applications, Dataverse, low-code development, and automation.

### Official Documentation

- [Dynamics 365](https://learn.microsoft.com/en-us/dynamics365/) — Dynamics 365 product documentation
- [Power Platform](https://learn.microsoft.com/en-us/power-platform/) — Overview of Power Platform
- [Dataverse](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/) — Managing data models, tables, and environments
- [Power Apps](https://learn.microsoft.com/en-us/power-apps/) — App development and administration
- [Power Automate](https://learn.microsoft.com/en-us/power-automate/) — Workflows and business automation
- [Power BI](https://learn.microsoft.com/en-us/power-bi/) — Data analysis and visualization
- [Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/) — Building AI agents
- [Dataverse MCP Server](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-mcp) — Working with Dataverse tables and data from MCP clients such as Copilot Studio, GitHub Copilot, and Claude

### GitHub / Samples

- [dynamics-365-customer-engagement](https://github.com/MicrosoftDocs/dynamics-365-customer-engagement) ![](https://shvyac.github.io/b/MicrosoftDocs/dynamics-365-customer-engagement.svg) — Dynamics 365 Customer Engagement documentation
- [power-platform](https://github.com/MicrosoftDocs/power-platform) ![](https://shvyac.github.io/b/MicrosoftDocs/power-platform.svg) — Power Platform documentation
- [PowerPlatformConnectors](https://github.com/microsoft/PowerPlatformConnectors) ![](https://shvyac.github.io/b/microsoft/PowerPlatformConnectors.svg) — Connector definitions and samples
- [powerapps-docs](https://github.com/MicrosoftDocs/powerapps-docs) ![](https://shvyac.github.io/b/MicrosoftDocs/powerapps-docs.svg) — Power Apps documentation
- [powerautomate-docs](https://github.com/MicrosoftDocs/power-automate-docs) ![](https://shvyac.github.io/b/MicrosoftDocs/power-automate-docs.svg) — Power Automate documentation
- [Dataverse-skills](https://github.com/microsoft/Dataverse-skills) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/microsoft/Dataverse-skills.svg) — Skill collection for AI coding agents, covering Dataverse MCP Server, its CLI, the Python SDK, and PAC CLI

## Security / Identity / Governance

Resources for authentication, authorization, threat protection, and governance to help you handle AI and business data securely.

### Official Documentation

- [Azure Security](https://learn.microsoft.com/en-us/azure/security/) — Fundamentals of Azure security
- [Microsoft Entra](https://learn.microsoft.com/en-us/entra/) — Identity, access management, and authentication
- [Zero Trust](https://learn.microsoft.com/en-us/security/zero-trust/) — Zero Trust design principles
- [Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/) — Cloud security posture management
- [Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/) — SIEM and security analytics
- [Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/) — Organizational policy and compliance
- [Microsoft Purview](https://learn.microsoft.com/en-us/purview/) — Data governance and compliance
- [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/) — Managing secrets, keys, and certificates
- [Microsoft Cloud Security Benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/introduction) — Azure security benchmarks

### GitHub / Tools

- [entra-docs](https://github.com/MicrosoftDocs/entra-docs) ![](https://shvyac.github.io/b/MicrosoftDocs/entra-docs.svg) — Microsoft Entra documentation
- [Threat Modeling Tool](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool) — Threat modeling tool
- [azure-policy](https://github.com/Azure/azure-policy) ![](https://shvyac.github.io/b/Azure/azure-policy.svg) — Azure Policy samples
- [Microsoft-Defender-for-Cloud](https://github.com/Azure/Microsoft-Defender-for-Cloud) ![](https://shvyac.github.io/b/Azure/Microsoft-Defender-for-Cloud.svg) — Policy, workbook, and automation samples for Defender for Cloud

## SDK / Samples / Tools

- [Azure SDK for .NET](https://github.com/Azure/azure-sdk-for-net) ![](https://shvyac.github.io/b/Azure/azure-sdk-for-net.svg) — .NET SDK
- [Azure SDK for Python](https://github.com/Azure/azure-sdk-for-python) ![](https://shvyac.github.io/b/Azure/azure-sdk-for-python.svg) — Python SDK
- [Azure SDK for JavaScript](https://github.com/Azure/azure-sdk-for-js) ![](https://shvyac.github.io/b/Azure/azure-sdk-for-js.svg) — JavaScript / TypeScript SDK
- [Azure SDK for Java](https://github.com/Azure/azure-sdk-for-java) ![](https://shvyac.github.io/b/Azure/azure-sdk-for-java.svg) — Java SDK
- [Azure SDK for Go](https://github.com/Azure/azure-sdk-for-go) ![](https://shvyac.github.io/b/Azure/azure-sdk-for-go.svg) — Go SDK
- [Azure Quickstart Templates](https://github.com/Azure/azure-quickstart-templates) ![](https://shvyac.github.io/b/Azure/azure-quickstart-templates.svg) — ARM templates
- [Azure Verified Modules](https://github.com/Azure/Azure-Verified-Modules) ![](https://shvyac.github.io/b/Azure/Azure-Verified-Modules.svg) — Official infrastructure as code (IaC) modules for Bicep and Terraform
- [Bicep](https://github.com/Azure/bicep) ![](https://shvyac.github.io/b/Azure/bicep.svg) — Infrastructure as code tool for managing Azure resources as code
- [Azure CLI](https://github.com/Azure/azure-cli) ![](https://shvyac.github.io/b/Azure/azure-cli.svg) — Azure command-line tool
- [Azure Functions Templates](https://github.com/Azure/azure-functions-templates) ![](https://shvyac.github.io/b/Azure/azure-functions-templates.svg) — Serverless function templates
- [azure-dev (azd)](https://github.com/Azure/azure-dev) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Azure/azure-dev.svg) — Azure Developer CLI for building, deploying, and monitoring AI apps (includes the azd ai extension for Foundry)
- [azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/microsoft/azure-devops-mcp.svg) — Official MCP server for working with Azure DevOps from agents

## Architecture / Cloud Adoption

Reference material on using the cloud, covering architecture, migration, operations, cost, and reliability.

- [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/) — Reference architectures and design guides
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/) — Reliability, security, and cost optimization
- [Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/) — Methodology for cloud adoption and governance
- [Azure Design Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/) — Cloud design patterns
- [Landing Zone Implementation Options](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/implementation-options) — Implementing large-scale Azure environments with Bicep, Terraform, and AVM
- [Azure Landing Zones](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/) — Secure Azure environments

## Learning Resources

### Microsoft Learn

- [Microsoft Learn](https://learn.microsoft.com/en-us/) — Official learning site for Microsoft products
- [Azure Learning Paths](https://learn.microsoft.com/en-us/training/azure/) — Structured learning for Azure
- [Azure AI Training](https://learn.microsoft.com/en-us/training/browse/?products=azure&terms=ai) — Learning content for Azure AI
- [Dynamics 365 Training](https://learn.microsoft.com/en-us/training/browse/?products=dynamics) — Learning content for Dynamics 365
- [Security Training](https://learn.microsoft.com/en-us/training/browse/?terms=security) — Security-related learning content
- [Azure Certifications](https://learn.microsoft.com/en-us/credentials/browse/?products=azure) — List of Azure certifications

### Recommended Learning Path

1. Learn the basics of Azure, networking, storage, and computing
2. Understand Microsoft Entra ID and least-privilege access control
3. Learn the basics of Azure AI / Azure OpenAI and RAG
4. Understand Dataverse, Dynamics 365, and Power Platform
5. Design protection and monitoring with Defender, Sentinel, Policy, and Purview
6. Review your production design against the Well-Architected Framework and the Cloud Adoption Framework

## Japanese Communities

- [JAZUG (Japan Azure User Group)](https://jazug.connpass.com/) — Japanese Azure user group (in Japanese)
- [Microsoft Tech Community](https://techcommunity.microsoft.com/) — Technical articles and discussions about Microsoft products
- [Microsoft Security Blog](https://www.microsoft.com/security/blog/) — Latest news on Microsoft security
- [Microsoft Reactor](https://developer.microsoft.com/en-us/reactor/) — Technical events and learning content
- [Dynamics 365 Community](https://community.dynamics.com/) — Dynamics 365 community

## Production Checklist

Before deploying to production, check the following points.

- [ ] Use Microsoft Entra ID and avoid shared accounts
- [ ] Grant users, apps, and services only the minimum permissions they need
- [ ] Do not store secrets or keys directly in code, logs, or configuration files
- [ ] Manage secrets with Key Vault or a similar service
- [ ] Consider network access, Private Endpoint, and Firewall requirements
- [ ] Define who and what can access Dataverse and AI data
- [ ] Design how personal and confidential information is classified, retained, and masked
- [ ] Address prompt injection, data leakage, and output validation
- [ ] Configure Azure Policy, Defender, audit logs, and alerts
- [ ] Define cost limits, rate limits, availability requirements, and incident procedures
- [ ] Integrate security checks into IaC and CI/CD
- [ ] Keep documentation, data flows, and threat models up to date

## Contributing

If you have a resource to suggest, pull requests are welcome as long as the resource meets the following criteria.

- Directly related to Microsoft Azure, Dynamics 365, Power Platform, Identity, or Security
- An official or reliable primary source
- Comes with a concise description and a working link
- Does not duplicate an existing resource
- Available in Japanese or English

In your issue or pull request, please explain why the resource should be added and specify the target category.

## License

The structure and compilation of this list are dedicated to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) ([LICENSE](LICENSE)). Each linked resource is subject to its own license and terms of use.

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
