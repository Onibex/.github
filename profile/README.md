<img width="4168" height="1064" alt="Onibex_logo-azul1213" src="https://github.com/user-attachments/assets/9514ac42-a356-41b4-9751-5c7d789cf713" />

# We are Onibex 👋

**Onibex connects your SAP ERP data to people, systems, and things in real time; all from a single platform, all while keeping your SAP core clean and compliant.**

Onibex is a global software and services company specialized in **SAP data integration**, **agentic AI**, and **B2B/B2C eCommerce**. We help enterprises unlock the full value of their SAP data through real-time streaming, intelligent automation, and self-service digital commerce, all built with SAP best practices and enterprise-grade governance.

- 🌐 Learn more about us at [onibex.com](https://www.onibex.com).
- 🚀 Take the [15-Hour Business Value Challenge](https://www.onibex.com).
- 📧 Get in touch: [contact@onibex.com](mailto:contact@onibex.com).

---

## Our Solutions

We offer three integrated solutions, each designed to solve a specific enterprise challenge while sharing the same SAP-verified foundation.

### 🔌 [OneConnect](https://github.com/Onibex/oneconnect-docs)

The only **SAP-verified** integration platform to extract real-time data and metadata from SAP ECC and S/4HANA into modern cloud data platforms. Available in the [SAP Store](https://store.sap.com).

OneConnect is composed of three integrated components:

- **Data Marketplace:** 150+ pre-packaged SAP Data Products, ready to deploy.
- **Connector for SAP:** SAP Data Modeler (low-code / no-code tool) + Smart Gateway (Kubernetes-based streaming engine powered by Apache Kafka and Confluent Schema Registry).
- **Premium Connectors:** Confluent Gold-Verified connectors for Databricks, Snowflake, and ClickHouse, with other connectors for many more destinations.

**Key capabilities:** real-time replication, automatic schema evolution, INSERT/UPDATE/DELETE support, idempotent writes, and cloud-agnostic deployment across AWS, Azure, GCP, and SAP BTP.

📖 [Explore the OneConnect documentation](https://github.com/Onibex/oneconnect-docs)

#### Smart Gateway source code

The Smart Gateway source code is public on GitHub, with one repository per component:

- **Deployment:** [oneconnect-deployment](https://github.com/Onibex/oneconnect-deployment) (Helm charts for AWS, Azure and Google Cloud, plus Terraform for AWS).
- **Platform services:** [api-gateway](https://github.com/Onibex/oneconnect-smartgateway-api-gateway), [auth](https://github.com/Onibex/oneconnect-smartgateway-auth), [builder](https://github.com/Onibex/oneconnect-smartgateway-builder), [frontend](https://github.com/Onibex/oneconnect-smartgateway-frontend), [cwc-back](https://github.com/Onibex/oneconnect-smartgateway-cwc-back), [email](https://github.com/Onibex/oneconnect-smartgateway-email), [logs](https://github.com/Onibex/oneconnect-smartgateway-logs), [metrics](https://github.com/Onibex/oneconnect-smartgateway-metrics) and [database](https://github.com/Onibex/oneconnect-smartgateway-database).
- **Workspace components:** [kafka-producer](https://github.com/Onibex/oneconnect-smartgateway-kafka-producer), [kafka-consumer](https://github.com/Onibex/oneconnect-smartgateway-kafka-consumer), [kafka-connect](https://github.com/Onibex/oneconnect-smartgateway-kafka-connect), [asksap](https://github.com/Onibex/oneconnect-smartgateway-asksap) and [sap-otel-bridge](https://github.com/Onibex/oneconnect-smartgateway-sap-otel-bridge).

💻 [See what each Smart Gateway repository does](https://github.com/Onibex/oneconnect-docs#smart-gateway-source-code)

---

### 🤖 ASK. Agentic Semantic Knowledge

**AI-powered semantic querying over your SAP Data Products.** ASK combines agentic AI, semantic search, and retrieval-augmented generation (RAG) to let business users ask natural-language questions about their SAP data and receive accurate, grounded, context-aware answers.

**What makes ASK different:** ASK is the **only semantic layer that operates at the Data Product level (Silver and Gold)**, not at the raw table level (Bronze) like every other semantic layer in the market. This means ASK understands your SAP data the way your business does, in terms of governed, business-ready Data Products, not fragmented technical tables. We built our own semantic layer because nothing in the market solved this problem.

Cloud-agnostic and deployment-flexible, ASK runs seamlessly on **SAP BTP Kyma**, hyperscaler Kubernetes (AWS, Azure, GCP), or any managed Kubernetes environment. It integrates natively with OneConnect to bring conversational intelligence to your real-time SAP data pipelines, with enterprise-grade governance and security.

**Key capabilities:** natural-language querying, agent orchestration, vector-based semantic search, **Graph reasoning at the Data Product level (Silver/Gold)**, RAG grounding on live SAP data, and role-aware conversational access.

📖 [Explore the ASK documentation](https://github.com/Onibex/agentic-semantic-knowledge-ask)

---

### 🛒 eCommerce 360°

An **all-inclusive B2B/B2C eCommerce platform** fully integrated with SAP ERP to manage your business end to end. 

**Key capabilities:**

- Self-service customer platform with product inventory, pricing, order placement, order history, and account statements.
- Native SAP integration for customer-specific pricing, inventory by plant, and real-time order flow.
- Communication tools: push notifications, ticketing system, live chat, and reports.
- Virtual tour and self-training capabilities for onboarding new users.
- AWS-certified infrastructure for enterprise-grade security, reliability, and scalability.

Onibex is the **only company in the world capable of offering a Proof of Concept integrated to your SAP system in 10 days**.

📖 [Explore the eCommerce documentation](https://github.com/Onibex/ecommerce-docs)

---

## Why Onibex

- ✅ **SAP-verified technology** available in the SAP Store.
- ✅ **Confluent Gold-Verified** connectors for real-time data streaming.
- ✅ **AWS-certified** eCommerce infrastructure.
- ✅ **Cloud-agnostic:** deploy on AWS, Azure, GCP, or SAP BTP.
- ✅ **Multidisciplinary team** with deep expertise in SAP, UX design, business processes, and enterprise integration.

---

## Connect with Us

- 🌐 **Website:** [www.onibex.com](https://www.onibex.com)
- 💼 **LinkedIn:** [linkedin.com/company/onibex](https://www.linkedin.com/company/onibex)
- 📧 **Email:** [contact@onibex.com](mailto:contact@onibex.com)
- 🛟 **Support:** [support@onibex.com](mailto:support@onibex.com)
