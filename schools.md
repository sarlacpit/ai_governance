This simple governance framework outlines core policies and practices a school should implement when utilising AI technology, particularly Large Language Models (LLMs). The framework focuses on mitigating security, privacy, integrity, and cost risks identified in the OWASP Top 10 for LLM Applications 2025 and general adversarial machine learning principles described by NIST.

The guidelines are organised into four critical domains: User Engagement and Misinformation, Data Handling and Privacy, System Security and Control, and Procurement and Supply Chain Management.

***

## AI Governance Framework for Schools

### I. User Engagement, Education, and Misinformation Management

Policies must ensure users understand the limitations of AI and prevent misuse that leads to misinformation or unintended behaviour.

| Risk Area | Policy/Action Required | Source Citation |
| :--- | :--- | :--- |
| **Prompt Injection** (LLM01) | **Educate users** (students and staff) on secure practices for interacting with LLMs. Train users on the importance of independent verification of generated content. | |
| **Misinformation/Overreliance** (LLM09) | Clearly **communicate the risks and limitations** to users, including the potential for LLMs to produce false or misleading information (hallucination). Encourage users to **cross-check LLM outputs** with trusted external sources (human oversight and fact-checking). | |
| **Transparency** | Design user interfaces that **clearly label AI-generated content** and inform users of reliability and accuracy limitations. Maintain **clear policies about data retention, usage, and deletion**, allowing users to **opt out** of having their data included in training processes. | |

### II. Data Handling and Privacy Protection

Policies must protect against the disclosure of sensitive data and the extraction of internal system information.

| Risk Area | Policy/Action Required | Source Citation |
| :--- | :--- | :--- |
| **Sensitive Information Disclosure** (LLM02) | **Integrate robust data sanitisation techniques** (scrubbing or masking sensitive content) to prevent user data from entering the LLM training model. Provide guidance on **avoiding the input of sensitive information** by users. | |
| **Input Validation** | Apply **strict input validation methods** to detect and filter out potentially harmful or sensitive data inputs. | |
| **System Prompt Leakage** (LLM07) | **Avoid embedding any sensitive information** (e.g., API keys, database names, credentials, user roles) directly in system prompts. **Conceal the System Preamble** from users to limit the ability to override or access internal configurations. | |
| **Guardrails and Controls** | **Ensure that critical controls** (like privilege separation and authorisation checks) **are enforced independently from the LLM** in a deterministic, auditable manner, rather than delegating them to the LLM via the system prompt. | |

### III. System Security and Control

Controls must govern the privileges granted to AI systems and ensure outputs are safely handled before interacting with other applications.

| Risk Area | Policy/Action Required | Source Citation |
| :--- | :--- | :--- |
| **Excessive Agency** (LLM06) | Adhere to the principle of **least privilege access**, restricting the model's access privileges and functionality to the **minimum necessary** for its intended operations. | |
| **Minimise Extensions** | **Limit the extensions, tools, or plugins** that LLM agents can call, only providing necessary functionality. Avoid open-ended extensions (e.g., running shell commands or fetching generic URLs) and opt for those with more granular functionality. | |
| **Human-in-the-Loop** | **Require human approval** (human-in-the-loop controls) for privileged or high-impact actions before they are executed. | |
| **Improper Output Handling** (LLM05) | **Treat the model as any other untrusted user** (adopting a zero-trust approach). **Define and validate expected output formats**. Apply proper **validation and sanitisation** on all responses coming from the model before passing them to backend functions or displaying them to users. | |
| **Unbounded Consumption** (LLM10) | Apply **rate limiting and user quotas** to restrict the number of requests a single entity can make in a given time period. **Continuously monitor resource usage and implement logging** to detect and respond to unusual patterns of consumption. | |

### IV. Procurement and Supply Chain Management

Establish rigorous vetting and monitoring procedures for all external components to manage risks associated with third-party reliance.

| Risk Area | Policy/Action Required | Source Citation |
| :--- | :--- | :--- |
| **Supply Chain Risks** (LLM03) | **Carefully vet data sources and suppliers**, including their Terms and Conditions (T&Cs) and privacy policies, using only trusted suppliers. Regularly **review and audit supplier security** and access policies. | |
| **Vetting Models** | **Only use models from verifiable sources**. Apply comprehensive **AI Red Teaming and Evaluations** when selecting a third-party model, especially in the use cases planned for the school, to test for security and intended behaviour. | |
| **Software Inventory** | Maintain an up-to-date inventory of components using a **Software Bill of Materials (SBOM)** to ensure an accurate and signed inventory, which prevents tampering. Use SBOMs to inventory all types of licenses involved and conduct regular compliance audits. | |
| **Data and Model Poisoning** (LLM04) | **Track data origins and transformations** using tools like OWASP CycloneDX or ML-BOM. **Vet data vendors rigorously** and validate model outputs against trusted sources to detect signs of poisoning. | |
