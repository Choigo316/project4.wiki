# SusDetector

**Group #:** 9  
**Team Members:** Noah V, Caleb C, Tien V, and Tanuj K  

---

# 1. Ethical Business Plan

## 1.A. Company Name

**Company Name:** SusDetector  
**Product:** Smart Home Security System  

---

## 1.B. Long-Term Vision Statement

### 1.B.1 Goals

Our company’s primary goal is to create a smart home security system that is affordable, easy to use, and accessible to everyday homeowners and renters. Many existing systems are expensive or complicated, so we aim to fill that gap by offering reliable protection without requiring technical expertise.

A key focus of our mission is our customers and stakeholders. We are committed to understanding the needs of homeowners, renters, families, and communities by actively listening to their concerns and feedback. Our goal is to design a product that not only protects property but also provides peace of mind.

We also aim to build strong relationships with stakeholders, including customers, partners, and community organizations, by being transparent, responsive, and accountable in everything we do.

Another goal is to use ethical and privacy-respecting technology. We want SusDetector to detect suspicious activity using AI and sensors while ensuring that users’ personal data is protected and never sold to third parties. Building trust with our customers is a major long-term priority.

Finally, we aim to expand SusDetector into a recognized and trusted brand in home safety. In the future, we hope to partner with local communities, schools, and neighborhood programs to promote safety awareness and provide security solutions for families who may not otherwise be able to afford them.

---

### 1.B.2 Idea Origination

This idea originated from observing how many homes and schools lack affordable security options. Through personal experiences, we realized that many people rely only on basic locks or outdated alarm systems.

We also noticed that some smart security products are too expensive or difficult to set up, which discourages people from using them. This inspired us to design SusDetector, a simple, smart, and budget-friendly system that alerts users to suspicious activity and helps them feel safer in their homes.

---

### 1.B.3 Purpose / Values / Mission

Our mission is to provide reliable and ethical smart home security solutions that protect people, respect privacy, and promote peace of mind.

We strive to design technology that is both innovative and responsible, ensuring safety without displacing user trust. Our core values include honesty, privacy protection, affordability, innovation, and community safety.

We believe technology should serve people in a positive way, so we are committed to transparent data practices and fair pricing so that more households can have quality security.

The purpose of our company is to increase safety in everyday living environments. By offering smart detection tools that are easy to install and use, we hope to empower individuals and families to take control of their home security while knowing their information is handled ethically.

---

### 1.B.4 Key Questions

The key guiding questions for our startup are:

1. How can we design a smart security system that is both effective and respectful of user privacy?

2. How can we keep SusDetector affordable while still delivering high-quality and reliable protection?

3. How can we build trust with customers and ensure they feel safe using our technology?

---

## 1.C. Strategy with Ethical Impacts AND Ethical Safeguards

### 1.C.1.1 OKR 1 Objective and Key Result

The objective of this OKR is to develop a highly accurate AI-powered threat detection system that minimizes both false positives and false negatives. In a security context, this balance is essential because excessive false alarms can reduce user trust and create alert fatigue, while missed threats can expose users to harm. The system must therefore identify dangerous activity reliably while avoiding unnecessary warnings that weaken its credibility. This objective is both a technical and an ethical requirement because the system’s performance directly affects user safety and trust.

The key results for this objective are to achieve high detection accuracy across a diverse demographic, reduce false alarms, and maintain a strong user satisfaction rating regarding alert reliability. Detection quality should be measured across different user groups and operating conditions so the model does not perform well for only one narrow population. Reducing false alarms is important because repeated incorrect alerts can cause users to ignore the system over time. User satisfaction is also a meaningful result because a threat detection tool is only effective if users trust its alerts in practice.

---

### 1.C.1.2 OKR 1 Metric(s) with Experiment(s)

One metric for this OKR is detection accuracy, measured by the percentage of correct threat and non-threat classifications across a labeled evaluation set. A second metric is false positive rate, measured by the proportion of benign events incorrectly flagged as threats. A third useful metric is false negative rate, which captures how often real threats are missed. These metrics together provide a more complete picture of model performance than accuracy alone, especially in a safety-sensitive system where different types of errors have different consequences.

To measure these metrics, we would run a controlled evaluation using a diverse dataset that includes multiple demographics, lighting conditions, device types, and environmental settings. The model’s predictions would be compared against ground-truth labels to calculate accuracy, precision, recall, false positive rate, and false negative rate. We would also conduct a user survey after testing to measure perceived alert reliability and confidence in the system’s decisions. This experiment matters because a model that performs well in testing but is not trusted by users may fail in real-world deployment.

---

## 1.C Strategy with Ethical Impacts AND Ethical Safeguards

---

### 1.C.1.1 OKR 1 Objective and Key Result

The objective of this OKR is to develop a highly accurate AI-powered threat detection system that minimizes both false positives and false negatives. In a security context, this balance is essential because excessive false alarms can reduce user trust and create alert fatigue, while missed threats can expose users to harm. The system must therefore identify dangerous activity reliably while avoiding unnecessary warnings that weaken its credibility. This objective is both a technical and an ethical requirement because the system’s performance directly affects user safety and trust.

The key results for this objective are to achieve high detection accuracy across a diverse demographic, reduce false alarms, and maintain a strong user satisfaction rating regarding alert reliability. Detection quality should be measured across different user groups and operating conditions so the model does not perform well for only one narrow population. Reducing false alarms is important because repeated incorrect alerts can cause users to ignore the system over time. User satisfaction is also a meaningful result because a threat detection tool is only effective if users trust its alerts in practice.

---

### 1.C.1.2 OKR 1 Metric(s) with Experiment(s)

One metric for this OKR is detection accuracy, measured by the percentage of correct threat and non-threat classifications across a labeled evaluation set. A second metric is false positive rate, measured by the proportion of benign events incorrectly flagged as threats. A third useful metric is false negative rate, which captures how often real threats are missed. These metrics together provide a more complete picture of model performance than accuracy alone, especially in a safety-sensitive system where different types of errors have different consequences.

To measure these metrics, we would run a controlled evaluation using a diverse dataset that includes multiple demographics, lighting conditions, device types, and environmental settings. The model’s predictions would be compared against ground-truth labels to calculate accuracy, precision, recall, false positive rate, and false negative rate. We would also conduct a user survey after testing to measure perceived alert reliability and confidence in the system’s decisions. This experiment matters because a model that performs well in testing but is not trusted by users may fail in real-world deployment.

---

### 1.C.1.3 OKR 1 Ethical Impact(s)/Issues(s)

The main ethical issues for this AI-powered threat detection startup are privacy, bias, security, and possible violations of user rights. Because the system may continuously monitor camera feeds, device signals, or network activity, it can collect highly sensitive data about users and bystanders. This creates a privacy risk when data is stored too long, shared too broadly, or accessed without proper authorization. Similar concerns appear in AI cybersecurity systems more broadly, where continuous monitoring can become excessive surveillance and undermine user privacy.

Bias is another major ethical concern because the model may not perform equally well across different demographic groups or environments. If the training data overrepresents certain lighting conditions, skin tones, body types, locations, or device behaviors, the system may generate more false alerts for some users than others. That can create unfair treatment, reduce trust, and cause real-world harm if certain people are more likely to be flagged as suspicious. This type of risk is not hypothetical; facial recognition and predictive policing systems have already produced wrongful suspicion and wrongful arrest in real cases, showing how biased AI can escalate into serious harm.

Security is also a concern because the threat detection system itself may become a target. If an attacker manipulates the input data, poisons the training set, or gains access to stored records, the system could fail to detect real threats or could generate false alerts on purpose. This would damage both safety and trust. In cybersecurity settings, AI systems can also be misused for purposes beyond their original intent, especially when stored data is reused for secondary objectives such as profiling, surveillance, or commercial analysis.

A real-world case that supports this concern is the wrongful arrest of Robert Williams after a facial recognition system incorrectly identified him as a suspect. That case demonstrates how an AI system can produce a false result that becomes harmful when humans treat the output as authoritative. As one report noted, the system’s suggestion was treated as a definitive match rather than as one uncertain input among many, which led to a serious rights violation. This is relevant to our startup because an inaccurate threat alert could similarly be treated as fact, producing unwarranted action against an innocent person.

The ethical risk is highest when the system is deployed in homes, schools, workplaces, or public-facing settings where multiple stakeholders are affected. For example, a false positive in a school could incorrectly identify a student or visitor as a threat, leading to unnecessary intervention or embarrassment. A false negative in a business could fail to detect a real security issue, putting employees and property at risk. In both cases, the consequences are not just technical failure but ethical harm because the system influences how people are monitored, judged, and treated. AI ethics research has repeatedly shown that systems trained on biased or incomplete data can create unequal outcomes and privacy harms even when their purpose is safety-oriented.

#### Expected Ethical Impact Risk Table

| Stakeholder | Financial Risk | Privacy Risk | Conflicting Interest | Violation of Rights |
|---|---|---|---|---|
| Customer / User | Mid | High | Mid | High |
| Organization / Client | High | Mid | High | Mid |
| System Administrator / Security Staff | Mid | Mid | Mid | Low |
| Monitored Bystander / Visitor | Low | High | Low | High |

The customer or user faces a high privacy risk because the system may collect sensitive activity data, including video, behavior, or device metadata. The violation-of-rights risk is also high because a false accusation or unnecessary alarm can lead to unfair scrutiny or intervention. Financial risk is mid because a malfunctioning system may create replacement costs, service fees, or losses from false decisions, while conflicting interest is mid because the user wants safety but may also want minimal surveillance.

The organization or client has a high financial risk because false negatives can lead to security incidents, property loss, liability, or reputation damage. Privacy risk is mid because the organization may store or manage user data, but it usually controls the system rather than being the primary subject of surveillance. Conflicting interest is high because the organization may prioritize security, monitoring, and compliance even when those goals increase surveillance or reduce employee autonomy.

The system administrator or security staff faces mid financial risk because they are responsible for uptime, model maintenance, and incident response, but they are usually not the main economic victim. Privacy risk is mid because administrators may access logs and alerts that contain sensitive information. Conflicting interest is mid because they must balance operational efficiency with careful oversight, and violation-of-rights risk is low because they are more often enforcers than targets of the system. Even so, poor configuration or overreliance on alerts can still contribute to harm if human review is weak.

The monitored bystander or visitor has low financial risk because they are usually not paying for or directly managing the service, but they face high privacy risk because they may be recorded without meaningful control. The violation-of-rights risk is also high because bystanders may be falsely flagged, watched, or questioned despite having done nothing wrong. Conflicting interest is low because they generally do not benefit from the system in proportion to the surveillance imposed on them. This is the stakeholder group most vulnerable to misuse because they may not even know they are being monitored.

---

### 1.C.1.4 OKR 1 Ethical Safeguards

To address these concerns, we will use privacy protection and bias auditing as core safeguards. Privacy protection will include collecting only the minimum data needed for threat detection, encrypting stored information, limiting access to authorized users, and using clear consent procedures so users understand what data is collected and why. Bias auditing will include evaluating performance across demographic groups, measuring error disparities, and retraining the model if one group experiences systematically worse outcomes. These safeguards should be built into the design process rather than added after deployment.

To implement these safeguards effectively, the project should involve machine learning engineers, privacy specialists, and domain experts who understand the system’s operating environment. Their role would be to review data practices, test for bias, and ensure that deployment aligns with responsible-use expectations. The effectiveness of the safeguards can be measured by tracking unauthorized access incidents, comparing performance across groups, and monitoring whether false positive and false negative rates improve over time. Because fairness and privacy can conflict in practice, these safeguards must be reviewed continuously rather than treated as a one-time fix.

---

## 1.C.2 OKR 2: Privacy and Data Protection Standards

### 1.C.2.1 OKR 2 Objective and Key Result

The objective of this OKR is to establish strong, industry-level privacy and data protection standards for a home surveillance system, ensuring that all user data is handled securely and responsibly. This is especially important because the system collects highly sensitive information such as video footage and audio from private spaces. While customers are the primary stakeholders, this objective also impacts the company, cloud providers, regulators, and even bystanders.

The key results are to fully encrypt all stored and transmitted data, enable users to permanently delete their data within 24 hours, and obtain a recognized cybersecurity certification such as ISO 27001 within one year to demonstrate compliance, accountability, and trustworthiness. These results show that SusDetector is not only focused on collecting useful security data but also on protecting that data from misuse, breaches, or unauthorized access.

---

### 1.C.2.2 OKR 2 Metric(s) with Experiment(s)

The success of this OKR will be evaluated using three main metrics: encryption rate, data deletion time, and certification status. Encryption rate ensures that all data is protected both in transit and at rest, while deletion time verifies that user requests are completed within the promised 24-hour window. Certification status confirms that the system meets established industry security standards.

These metrics will be tested through a combination of internal security audits, third-party penetration testing, and continuous monitoring of system logs. In addition, large-scale simulations of deletion requests will be conducted to measure average and maximum completion times. Pre-audit assessments will also be used to identify and fix issues before undergoing formal certification.

#### Expected Ethical Impact Risk Table

| Stakeholder | Financial Risk | Privacy Risk | Conflicting Interest | Violation of Rights |
|---|---|---|---|---|
| Customers | Mid | High | Mid | High |
| Company | High | Mid | High | Mid |
| Insurance Companies | Low | Low | Mid | Low |
| Cloud Providers | Mid | Mid | Mid | Low |
| Government | Low | Low | Mid | Low |
| Law Enforcement | Low | Low | High | Mid |
| Neighbors / Visitors | Low | High | Low | High |

Customers face high privacy and rights risks because the system collects sensitive information from their homes. If the data is stolen, misused, or retained longer than promised, customers may lose control over private household information. Their financial risk is mid because security failures could lead to repair costs, subscription losses, or harm from missed alerts.

The company faces high financial risk because privacy failures can result in lawsuits, regulatory penalties, customer loss, and reputation damage. The company also has a high conflicting interest because it may want to collect more data to improve the product, while users may want stronger privacy and less surveillance.

Insurance companies face lower privacy and financial risks because they are not the primary users of the system. However, they may have a mid conflicting interest because they could benefit from access to security data when evaluating claims or risk.

Cloud providers face mid financial and privacy risks because they may store or transmit sensitive user information. If cloud systems are breached or misconfigured, they can contribute to privacy harm even if they did not design the security product.

Government and law enforcement have low direct privacy risks, but law enforcement has a high conflicting interest because access to surveillance footage may help investigations while also threatening user privacy and consent. Neighbors and visitors face high privacy and rights risks because they may be recorded without choosing to use the product or fully understanding how the data is handled.

---

### 1.C.2.3 OKR 2 Ethical Impact(s)/Issue(s)

This OKR introduces several important ethical concerns, particularly around privacy, data security, and user autonomy. There is a risk that users may believe their data is fully secure when vulnerabilities still exist, leading to a false sense of safety. Unauthorized access by employees, hackers, or third parties could result in serious privacy violations.

Conflicts may also arise between user rights, such as the ability to delete data, and law enforcement requests for access to that same data. Customers and bystanders face the highest risks due to continuous monitoring and potential misuse of personal information, while the company faces significant financial, legal, and reputational consequences if protections fail.

These issues highlight the broader ethical challenge of balancing security, transparency, and individual rights. A home security system should protect users, but it should not create a new source of danger by storing private video, audio, or behavioral information in ways that users cannot control.

---

### 1.C.2.4 OKR 2 Ethical Safeguards

To mitigate these risks, the system will implement several key safeguards focused on security, accountability, and user control. End-to-end encryption will be used to protect all data, combined with strict limitations on employee access and the use of multi-factor authentication.

A verified 24-hour data deletion system will ensure that users can fully remove their data from both active and backup storage, with confirmation provided upon completion. The company will also pursue third-party cybersecurity certification to validate its practices and maintain high standards over time.

Additionally, transparency features such as user-accessible access logs will allow individuals to see when and how their data is used. These safeguards will be continuously monitored, audited, and improved to ensure they remain effective as threats and technologies evolve.

---

## 1.C.3 OKR 3: User Trust, Transparency, and Adoption

### 1.C.3.1 OKR 3 Objective and Key Result

The objective of this OKR is to build strong user trust and adoption of our AI-based smart home security system by providing clear transparency, user control, and understanding of how monitoring and personal data are used. This objective is focused on the customer because trust cannot be built through marketing language alone. It must come from the customer’s day-to-day experience with the system and from whether users genuinely understand how the product works.

SusDetector serves a wide range of users, including homeowners, renters, families with children, working adults, and older adults seeking more safety at home. These users may differ in income, age, gender, race and ethnicity, disability status, technical comfort, and personal expectations of privacy. Because of this, trust must be designed into the product in a way that works for different groups rather than assuming all users will interpret the system the same way.

The key results for this OKR are to achieve an average user trust score of 8 out of 10 in annual customer surveys, ensure at least 90% of users understand when monitoring occurs and how their data is used, achieve a 70% opt-in rate for advanced AI monitoring features, and maintain a monthly active user retention rate of at least 70% after 6 months.

---

### 1.C.3.2 OKR 3 Metric(s) with Experiment(s)

The first metric is user trust. SusDetector will measure trust through an annual survey administered to at least 300 participants who reflect the company’s target demographics across age, race and ethnicity, gender, income, and technical skill level. Participants will use the system in a guided home-simulation study and then answer survey questions about whether they understand when SusDetector is recording or analyzing activity, whether they understand what data stays on the device and what data is sent to the cloud, whether they can easily find and change privacy settings, whether they trust SusDetector not to use their data beyond what is clearly disclosed, whether they believe their household data is protected, and whether they would recommend the product to others. The trust score will be based on the average of the trust, data protection, and recommendation questions, and the target is an average score of 8.0 or higher.

The second metric is user understanding of monitoring and data use. This should not be measured only by self-report, because a user may feel confident without actually understanding the system. After onboarding, participants will complete a comprehension test and practical tasks such as identifying when live monitoring is on, locating where cloud backup is enabled, and deleting a saved clip or requesting data deletion. A participant counts as successful only if that person answers at least four out of five comprehension questions correctly and completes all required tasks without assistance. SusDetector meets this target when at least 90% of tested users succeed.

The third metric is the opt-in rate for advanced AI features, such as behavioral pattern analysis or expanded smart-alert categories. To measure this fairly, SusDetector will run an A/B experiment. One group will see a basic settings page, while another group will see a transparency-first dashboard that explains what the feature does, what extra data it uses, what stays local, and how the feature can be turned off later. The company will compare opt-in rates while also checking whether users in the transparency-first group report higher trust and better understanding. A 70% opt-in rate is only considered successful if it is achieved without deceptive defaults or confusing wording.

The fourth metric is monthly active user retention after 6 months. SusDetector will track this using cohort analysis. A user will count as active only if that person performs a meaningful action, such as reviewing an alert, changing a privacy setting, or checking recorded activity, at least twice per month. This prevents the company from inflating success with customers who install the system but never really use it. If retention drops below the target, the company will compare exit surveys, support tickets, and user confusion points in the app to determine whether the cause is weak performance, privacy concerns, or poor onboarding.

---

### 1.C.3.3 OKR 3 Ethical Impact(s)/Issue(s)

The most important ethical issue tied to this OKR is that trust can be manufactured through interface design even when a system is actually collecting more data than users reasonably expect. Because this OKR is specifically about transparency, user control, and understanding of monitoring, any mismatch between what SusDetector says and what it actually does would be an ethical failure at the core of the objective.

This connects to the Google Cookie Placement litigation, where the case raised concerns about tracking practices that conflicted with user expectations and public statements. That example is useful because it shows how privacy disputes involving consent, tracking, and misleading practices can remain serious and legally complex for years. For SusDetector, a similar ethical failure would happen if the company publicly promised user control and clear notice while quietly expanding surveillance, retaining more footage than disclosed, or making privacy settings difficult to find. The issue is not only whether data is collected, but whether people meaningfully understand and consent to that collection.

A second ethical issue is surveillance spillover. A smart home system does not only monitor the customer who purchased it. It may also record children, roommates, caregivers, delivery workers, neighbors, and guests who never agreed to be part of a data system.

A third ethical issue is AI bias. If the threat-detection model is trained on narrow or unrepresentative data, it may generate more false alerts for certain groups, neighborhoods, body types, clothing styles, skin tones, or movement patterns. That could unfairly treat some people as more suspicious than others.

A fourth ethical issue is security. Because home security systems collect highly sensitive footage and household behavior patterns, weak access controls or poor encryption could expose private data to hackers, stalkers, or abusive insiders.

---

### 1.C.3.4 OKR 3 Ethical Safeguards

To address these concerns, SusDetector should follow a privacy-first model using privacy-by-design principles. Privacy controls should not be added after the system is built. Instead, transparency, visibility, and usability should be built into the product from the start.

In practice, this means SusDetector should use visual indicators and an audible recording alert when monitoring begins. It should also provide a transparent privacy dashboard that clearly shows what data is being collected, where it is stored, and how users can turn features off. Advanced analytics should use privacy-friendly defaults, and users should be able to pause recording in a single step during private events such as family gatherings or in-home health visits. These features should be designed with input from UX designers, accessibility experts, privacy attorneys, and actual users from the target customer base. Their effectiveness should then be tested through comprehension studies, trust surveys, and usability testing.

SusDetector also needs a bias and accountability safeguard for its AI model. Training and testing data should be validated across different environments, lighting conditions, household structures, mobility patterns, and demographic groups. The company should measure false positives and false negatives by subgroup rather than reporting only a single overall accuracy score. In addition, an external reviewer or ethics advisor should audit whether certain groups are being flagged more often than others. The company should conduct a documented fairness review before deployment and again after major model updates.

Finally, SusDetector needs strong cybersecurity safeguards. All sensitive data should be encrypted during transmission and storage. Remote access to the application should require multi-factor authentication. The company should minimize the amount of footage stored in the cloud, deliver updates securely, maintain audit trails of access to footage, and perform both internal penetration testing and external security audits before deployment and on a regular basis after release. These measures support the credibility of the OKR because trust should come from measurable protections, good design decisions, and real accountability rather than from branding alone.

---

## 1.C.4 OKR 4: Responsible AI Oversight, Transparency, and Legal Compliance

### 1.C.4.1 OKR 4 Objective and Key Result

The objective of this OKR is to ensure SusDetector operates as a responsible AI home surveillance system by maintaining transparency, legal compliance, and ethical oversight to protect both users and bystanders. Because SusDetector uses AI, cameras, sensors, and security alerts in private spaces, the company must make sure its system does not become a tool for excessive surveillance or unclear data collection.

This OKR focuses on accountability. It is not enough for SusDetector to say that it protects privacy. The company must prove this through audits, reports, user controls, and legal compliance. This objective affects several stakeholders, including customers, company leadership, government regulators, law enforcement, neighbors, visitors, and other people who may be recorded even though they did not purchase the product.

The key results for this OKR are to conduct biannual independent ethical audits, publish annual transparency reports, ensure compliance with GDPR, CCPA, and biometric privacy laws, and establish an external ethics advisory board. These key results directly impact stakeholders in different ways. Users benefit from increased privacy protection and trust in the system. The company reduces legal and reputational risks by maintaining ethical standards. Government regulators benefit from clearer compliance practices, while bystanders such as neighbors, guests, and delivery workers gain stronger protection against non-consensual surveillance.

SusDetector serves a diverse population across different income levels, races, genders, ages, and housing situations. This diversity matters because different groups may experience surveillance technologies differently, especially when it comes to privacy concerns, algorithmic bias, and unequal monitoring. Conflicts may also arise between stakeholders. For example, improving AI accuracy may require more data collection, but more data collection can increase privacy risks for users and bystanders. This OKR addresses that tension by prioritizing transparency, independent audits, and strict legal compliance.

---

### 1.C.4.2 OKR 4 Metric(s) with Experiment(s)

The success of this OKR will be measured using four main metrics: completed ethical audits, user trust score, privacy-related complaints, and compliance status. Completed ethical audits will measure whether SusDetector actually follows through on its promise of outside review. The target is to complete 100% of planned audits each year. User trust score will measure whether users believe the company is transparent and responsible. The target is at least an 85% positive trust rating. Privacy-related complaints will be tracked over time, with the goal of creating a decreasing trend. Compliance status will measure whether SusDetector meets GDPR, CCPA, and biometric privacy requirements.

The first experiment will be an A/B test of different transparency interfaces. One group of users will see a standard consent prompt, while another group will see a clearer transparency-first consent prompt that explains what data is collected, when monitoring occurs, how long data is stored, and how users can delete it. SusDetector will compare trust scores, opt-in rates, and user understanding between both groups.

The second experiment will involve third-party ethical audits. Independent reviewers will examine SusDetector’s data collection practices, AI model behavior, privacy controls, and user consent process. The goal is to identify problems that internal teams may miss and ensure the company is not marking its own homework.

The third experiment will be a simulated data breach response test. SusDetector will run controlled security drills to test how quickly the company detects, reports, and responds to a possible breach. This experiment matters because a privacy policy is only meaningful if the company can actually protect user data during real security incidents.

The fourth experiment will involve reviewing privacy-related complaints and support tickets. SusDetector will track whether users are confused about monitoring, data deletion, access logs, or consent settings. If the same problem appears repeatedly, the company will update the interface, documentation, or policy to reduce confusion.

#### OKR 4 Metrics Table

| Metric | Target | Why It Matters |
|---|---|---|
| Completed ethical audits | 100% of planned audits completed each year | Shows that SusDetector is being reviewed by outside experts |
| User trust score | At least 85% positive trust rating | Measures whether users believe the company is transparent and responsible |
| Privacy-related complaints | Decreasing trend over time | Shows whether privacy safeguards are actually reducing user concerns |
| Compliance status | GDPR, CCPA, and biometric privacy compliance achieved | Shows that the company follows major privacy and data protection laws |

---

### 1.C.4.3 OKR 4 Ethical Impact(s)/Issue(s)

The first major ethical issue is privacy violation. SusDetector may continuously collect data from cameras, sensors, or AI monitoring tools. This creates a risk of capturing sensitive personal behavior without full awareness or consent. This concern is especially serious for bystanders, such as visitors, neighbors, children, roommates, caregivers, and delivery workers, because they may be monitored without directly agreeing to use the system.

The second ethical issue is lack of transparency. If users do not clearly understand when and how their data is collected, they cannot provide meaningful consent. A user may believe the system is only recording during emergencies, when it may actually be analyzing activity more often. This would weaken trust and create a gap between what users expect and what the system actually does.

The third ethical issue is surveillance misuse. A home security system can protect people, but it can also be used too aggressively. For example, someone could use the system to monitor family members, employees, tenants, guests, or neighbors beyond reasonable security needs. This creates a conflict between safety and personal freedom.

The fourth ethical issue is legal and compliance risk. If SusDetector fails to comply with privacy laws such as GDPR, CCPA, or biometric privacy laws, users may lose control over their data. The company may also face lawsuits, fines, reputational damage, and loss of customer trust.

A real-world example connected to this concern is the Amazon Ring controversy, where surveillance camera footage and law enforcement access raised concerns about user consent, privacy, and transparency. This example shows how home surveillance technology can damage public trust when users do not clearly understand how footage may be shared or used.

#### Expected Ethical Impact Risk Table

| Stakeholder | Financial Risk | Privacy Risk | Conflicting Interest | Violation of Rights |
|---|---|---|---|---|
| Customers | Mid | High | Mid | High |
| Company | High | Mid | High | Mid |
| Government Regulators | Low | Low | Mid | Low |
| Law Enforcement | Low | Low | High | Mid |
| Neighbors / Visitors | Low | High | Low | High |
| Ethics Advisory Board | Low | Low | Mid | Low |

Customers face high privacy and rights risks because they are directly affected by how data is collected, stored, and shared. If the system is unclear or too invasive, users may lose control over their own home data.

The company faces high financial risk because privacy failures can lead to lawsuits, regulatory penalties, customer loss, and damage to reputation. The company also has a high conflicting interest because it may want to collect more data to improve AI performance, while users may want less monitoring.

Government regulators face lower direct privacy and financial risk, but they have an important role in protecting public rights. Their main concern is ensuring that SusDetector follows privacy and biometric data laws.

Law enforcement may benefit from access to footage, but that creates a high conflicting interest. Public safety goals may conflict with user privacy and consent.

Neighbors and visitors face high privacy and rights risks because they may be recorded without choosing to use SusDetector. This group is especially vulnerable because they may not know when monitoring is happening or how their data is being used.

---

### 1.C.4.4 OKR 4 Ethical Safeguards

To address these concerns, SusDetector will implement independent ethical audits. These audits will be conducted by outside experts at least twice per year. The auditors will review the company’s AI model, privacy policy, user consent process, data access records, and compliance practices. This safeguard helps prevent the company from ignoring ethical problems or relying only on internal judgment.

SusDetector will also publish annual transparency reports. These reports will explain what data is collected, how long it is stored, how many deletion requests were completed, whether law enforcement requested access, and what major privacy improvements were made during the year. This gives users and regulators a clearer view of how the company operates.

Another safeguard is strict regulatory compliance. SusDetector will follow GDPR, CCPA, and relevant biometric privacy laws. This includes protecting user rights such as consent, access, deletion, correction, and data portability where required. Legal compliance will not be treated as the final goal, but as the minimum standard for responsible operation.

The company will also create an external ethics advisory board. This board will include experts in AI ethics, cybersecurity, privacy law, and civil rights. The board will review high-risk product decisions, advise on surveillance concerns, and help identify possible harms before new features are released.

Finally, SusDetector will provide strong user control features. Users will be able to pause recording, delete data, view access logs, control cloud storage, and manage AI monitoring features. The system will use clear consent prompts rather than confusing defaults. These safeguards directly reduce privacy violations, improve transparency, and create accountability across all stakeholder groups.