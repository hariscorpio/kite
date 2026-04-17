# **PRD: Project Kite (FDaaS)**

**Document Status:** Drafting

**Date:** February 12, 2026

**Product:** Salesforce Marketing Cloud \- Fraud Detection as a Service (FDaaS)

## **Points of Contact**

* **Product Manager:** \[\[TBD\]\]  
* **Scrum Team:** \[\[TBD\]\]  
* **Engineer(s):** \[\[TBD\]\]  
* **Engineering Manager:** \[\[TBD\]\]  
* **Architect:** Sarah Jenkins (Integrity Architect)  
* **UX Designer:** \[\[TBD\]\]  
* **CX Writer:** \[\[TBD\]\]  
* **R\&I Researcher:** \[\[TBD\]\]  
* **Legal:** \[\[TBD\]\]

## **Summary**

### **Business Justification**

Salesforce Marketing Cloud (SFMC) incurred an estimated **$6–8 million in losses** last year due to "silent leaks"—unauthorized traffic, entitlement creep, and architectural misuse. Kite is an intelligent middleware layer designed to identify and block these non-billable events (AIT, Scripting Arbitrage, and Billing Evasion) before they hit the bottom line. Every dollar recovered by Kite has a nearly 100% contribution margin.

### **Problem Statement**

* **Current State:** Sophisticated users and bad actors exploit the "Pay-per-Send" model by using "Unlimited-per-Render" compute power. They perform heavy-duty middleware tasks (data syncs) for free or trigger "Artificial Inflation of Traffic" (AIT) to premium-rate numbers, forcing Salesforce to absorb carrier costs.  
* **Target State:** A "zero-touch" middleware engine that distinguishes between high-value personalization and architectural bypass, ensuring usage integrity.  
* **Success Metrics:** \* Recover $3–4M in operational costs within H2 2026\.  
  * 50%+ reduction in unauthorized carrier spend for SMS/Email.  
  * Zero false-positives for high-volume enterprise senders.  
* **Market Opportunity:** Internal Enterprise TAM is $1.8B annually across the Global 2,000. Once proven internally, Kite can pivot to a premium "Security & Governance" add-on for customers.

## **Objectives**

### **V2MOM Alignment**

* **Trust:** Protect customer credentials and platform integrity from "Ghost Integrations."  
* **Innovation:** Provide the necessary "Safety Rail" for the Agentforce (AI Agent) era.  
* **Success:** Ensure Gross Margin health for SFMC infrastructure.

## **User Personas**

### **1\. David Chen | The Margin Controller**

* **Role:** Director of Cloud Operations Finance.  
* **Context:** 18 years in FinOps; highly analytical.  
* **Goals:** 100% billable compute/carrier costs; recover $6-8M leak.  
* **Pain Points:** "Carrier Cost Leakage" and users who use RaiseError() to evade billing after processing millions of rows.

### **2\. Sarah Jenkins | The Integrity Architect**

* **Role:** Principal Security & Platform Architect.  
* **Context:** 12 years in Cybersecurity; expert in API traffic patterns.  
* **Goals:** Visibility into "headless" actors and preventing "Scripting Resource Arbitrage."  
* **Pain Points:** The "Visibility Gap" between legitimate complex personalization and middleware substitution.

### **3\. Marcus Thorne | The AI Governance Lead**

* **Role:** VP of Product, Agentforce & Automation.  
* **Context:** Focused on "Safe Scaling" of autonomous agents.  
* **Goals:** Prevent "Automation Runaway" costs.  
* **Pain Points:** Fear that a single malfunctioning agent could exhaust a customer's budget in seconds.

## **Jobs to Be Done & Key Deliverables**

| Priority | Job to be Done | Acceptance Criteria |
| :---- | :---- | :---- |
| **P0** | Block AIT at the middleware layer to stop paying carrier fees for fraudulent SMS. | \>50% reduction in unauthorized spend; Real-time premium cluster detection. |
| **P0** | Detect "Billing Evasion via Aborted Sends" to recover compute costs. | Automated detection of "High-Processing, Zero-Output" events; 10% recovery fee. |
| **P0** | Set hard caps on Agentforce velocity to prevent budget exhaustion. | Sub-second latency on rate-limit decisions; "Kill-Switch" protocols for 400% spikes. |
| **P1** | Identify "Ghost Integrations" and credential exfiltration. | Temporal anomaly alerts; automated notification on "Scope Creep" (e.g. Lead write to Finance read). |
| **P2** | Monitor "Scripting Resource Arbitrage" for monetization. | Identification of scripts performing data syncs vs. personalization; linking to CID. |
| **P3** | Package logic as a "Security & Governance" customer add-on. | Integration with Org62 for customer-facing dashboards and self-service toggles. |

## **User Experience**

* **Internal Admin (FinOps):** Accesses a "Revenue Recovery Heatmap" showing Orgs with high processed-data-to-billable-output ratios.  
* **Security Ops:** Receives PagerDuty alerts for "Global Kill-Switch" triggers when traffic deviates \>400% from 30-day averages.  
* **End-User (Future):** Receives "Usage Integrity" alerts in their own portal when Kite blocks a suspected AIT attack on their Triggered Sends.

## **Functional Requirements**

### **Feature List**

| Priority | Feature | Description |
| :---- | :---- | :---- |
| **P0** | **Agentforce Velocity Governor** | Real-time rate-limiter for AI-triggered events to prevent "hallucination loops." |
| **P0** | **AIT "Zero-Touch" Interceptor** | Filter that identifies and drops traffic destined for premium-rate blackholes. |
| **P0** | **RaiseError() Payload Recovery** | Identifies sessions processing data but calling RaiseError() to bypass billing. |
| **P1** | **Temporal Access Fingerprinting** | Maps API token activity against typical business hours and geography to find anomalies. |
| **P1** | **Scope Creep Firewall** | Alerts when a token for simple tasks (Leads) attempts high-risk tasks (Financials). |
| **P2** | **Headless Actor Discovery** | Scans for stagnant API keys showing high activity to identify legacy vendor risks. |

## **Instrumentation & Quality**

### **Performance**

* **Latency:** Kite must operate with sub-second decision latency to ensure it does not slow down legitimate triggered sends.  
* **Throughput:** Must handle peak "Black Friday" volumes without degradation.

### **Security**

* **Authentication:** Cryptographic "Verified Agent Handshake" for all Agentforce traffic.  
* **Access Control:** Least-privilege enforcement for all API Client IDs based on historical baseline scopes.

### **Compatibility**

* **Integration:** Must sync seamlessly with **Org62** for billing and **MCE Core Routing Engine** for real-time packet dropping.

## **Dependencies**

* **Internal:** Requires deep integration with the MCE Message Router and the compute engine (AMPScript/Handlebars).  
* **External:** Relies on a "Global Blackhole Registry" of fraudulent SMS aggregators.

## **Risks and Mitigations**

* **Risk:** False Positives (blocking a legitimate high-volume marketing burst).  
  * *Mitigation:* Use "Soft Match" logic to route suspicious traffic through a low-cost verification path rather than hard dropping.  
* **Risk:** Customer Friction (charging for aborted sends).  
  * *Mitigation:* Clear communication and dashboard visibility showing *why* the fee was applied (e.g., detecting data sync patterns).

## **Pricing Model (Future Commercialization)**

| Feature | Your Product (Kite) | Amazon Fraud Detector | Sift/Kount |
| :---- | :---- | :---- | :---- |
| **Internal Ops** | $0 (Cost Recovery) | N/A | N/A |
| **Security Add-on** | **\[\[TBD\]\]** | Usage-based | Transaction-based |
| **AIT Protection** | **Included** | Limited | Focus on B2C CC Fraud |

## **Questions & Resources**

| Question | Comment | Owner | Status |
| :---- | :---- | :---- | :---- |
| Who is the lead PM? | Need a primary contact for the Scrum team. | Leadership | Open |
| Exact latency budget? | Engineering needs to know the "overhead" allowed per API call. | Engineering | Open |
| Legal review for recovery fees? | Can we legally charge a 10% fee for aborted scripts? | Legal | Open |

**Additional Resources:**

* [Kite Concept Explainer (HTML)](https://www.google.com/search?q=./Kite%2520concept%2520explainer.html)  
* [Process Maps & Flow Strategy](https://www.google.com/search?q=./Kite%2520Process%2520Maps.html)  
* [Market Research: FDaaS for B2B SaaS](https://www.google.com/search?q=./Market%2520Research%2520-%2520FDaaS%2520for%2520B2B%2520SaaS.md)