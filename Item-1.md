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

### 1.C.1.3 OKR 1 Ethical Impact(s)/Issues(s)

The main ethical issues for this AI-powered threat detection startup are privacy, bias, security, and possible violations of user rights. Because the system may continuously monitor camera feeds, device signals, or network activity, it can collect highly sensitive data about users and bystanders. This creates a privacy risk when data is stored too long, shared too broadly, or accessed without proper authorization. Similar concerns appear in AI cybersecurity systems more broadly, where continuous monitoring can become excessive surveillance and undermine user privacy.

Bias is another major ethical concern because the model may not perform equally well across different demographic groups or environments. If the training data overrepresents certain lighting conditions, skin tones, body types, locations, or device behaviors, the system may generate more false alerts for some users than others. That can create unfair treatment, reduce trust, and cause real-world harm if certain people are more likely to be flagged as suspicious. This type of risk is not hypothetical; facial recognition and predictive policing systems have already produced wrongful suspicion and wrongful arrest in real cases, showing how biased AI can escalate into serious harm.

Security is also a concern because the threat detection system itself may become a target. If an attacker manipulates the input data, poisons the training set, or gains access to stored records, the system could fail to detect real threats or could generate false alerts on purpose. This would damage both safety and trust. In cybersecurity settings, AI systems can also be misused for purposes beyond their original intent, especially when stored data is reused for secondary objectives such as profiling, surveillance, or commercial analysis.

A real-world case that supports this concern is the wrongful arrest of Robert Williams after a facial recognition system incorrectly identified him as a suspect. That case demonstrates how an AI system can produce a false result that becomes harmful when humans treat the output as authoritative. As one report noted, the system’s suggestion was treated as a definitive match rather than as one uncertain input among many, which led to a serious rights violation. This is relevant to our startup because an inaccurate threat alert could similarly be treated as fact, producing unwarranted action against an innocent person.

The ethical risk is highest when the system is deployed in homes, schools, workplaces, or public-facing settings where multiple stakeholders are affected. For example, a false positive in a school could incorrectly identify a student or visitor as a threat, leading to unnecessary intervention or embarrassment. A false negative in a business could fail to detect a real security issue, putting employees and property at risk. In both cases, the consequences are not just technical failure but ethical harm because the system influences how people are monitored, judged, and treated. AI ethics research has repeatedly shown that systems trained on biased or incomplete data can create unequal outcomes and privacy harms even when their purpose is safety-oriented.
