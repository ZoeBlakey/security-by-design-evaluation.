# Evaluation of Security by Design

**Qualification:** NCFE Cyber Security  
**Learner:** Zoe Blakey  
**Evidence type:** Written report and practical case-study evaluation  
**Case study:** Alderwick Systems Ltd. (fictional)

---

## 1. Executive summary

This report evaluates the advantages and disadvantages of security by design. Security by design means considering and incorporating security requirements from the beginning of a system, service or process, and maintaining those controls throughout its life. It is a proactive approach: the organisation identifies risks and plans suitable controls before an incident occurs, rather than relying only on responses after an attack.

The report uses Alderwick Systems Ltd., a fictional small-to-medium-sized business, to examine physical, technical and human security. The case study considers a keycard access system, alongside network security and employee awareness. Overall, security by design can reduce the likelihood and impact of incidents, support business continuity and protect information. However, it requires investment, maintenance and careful configuration, and it cannot guarantee that every attack will be prevented.

## 2. Introduction

Organisations depend on buildings, devices, networks, applications and information. These assets can be exposed to threats such as unauthorised physical access, malware, phishing, stolen credentials and accidental disclosure.

Security by design is the practice of making security part of the initial planning and development of a system or process. For example, a business planning a new office access system should decide from the outset who needs access, which areas should be restricted, how access will be recorded and what should happen if a card is lost or the system fails.

This differs from adding security only after a weakness or incident has been discovered. Addressing security early can make controls easier to integrate and can reduce the cost and disruption of later changes. However, the best controls depend on the organisation's risks, resources and operational needs.

## 3. Principles and examples

Security by design can be applied across several areas:

- **Physical security:** keycards, controlled doors, visitor procedures and protection of server rooms.
- **Technical security:** firewalls, secure configuration, encryption, multi-factor authentication (MFA), patching and logging.
- **Administrative and human security:** access policies, staff training, incident reporting and procedures for lost devices or credentials.

Several principles help make these controls effective:

### 3.1 Least privilege

Users should receive only the access needed to perform their roles. For example, an employee who works in sales should not automatically be able to enter a server room or view payroll records.

### 3.2 Defence in depth

Organisations should use multiple complementary controls rather than relying on one measure. A keycard may control entry to a room, while a separate login, MFA and permissions protect the systems and information inside it.

### 3.3 Secure defaults and access management

Systems should be configured securely from the start. Access should be granted deliberately, reviewed when roles change and removed when it is no longer required.

### 3.4 Monitoring and maintenance

Logs, alerts, updates and periodic reviews help an organisation identify misuse, detect weaknesses and keep controls effective as threats and business needs change.

## 4. Advantages of security by design

### 4.1 Earlier identification of risks

Considering security during planning can reveal weaknesses before a system is deployed. It may be easier and less disruptive to change an access design or correct a permission model during development than after staff and business processes depend on it.

### 4.2 Reduced likelihood and impact of incidents

Controls such as MFA, restricted permissions, encryption and access monitoring can make unauthorised access more difficult. No single control prevents every attack, but several well-chosen controls can reduce the chance of an incident and limit its impact.

### 4.3 Financial and operational benefits

A successful incident can create costs through investigation, recovery, lost working time, specialist support, legal obligations and reputational damage. Preventative measures have an upfront cost, but may reduce the likelihood of larger losses. This is not guaranteed: the value of an investment depends on the risks it addresses and how well it is implemented.

### 4.4 Protection of information and trust

Security controls help protect employee, customer and business information from unauthorised access or disclosure. Demonstrating that information is handled responsibly can also support customer and employee confidence.

### 4.5 Support for continuity and compliance

Planning for security failures, backups and incident response can help an organisation continue operating during disruption. Security controls can also help an organisation meet relevant legal, contractual and industry requirements, although compliance depends on the specific requirements and the organisation's wider practices.

## 5. Disadvantages and limitations

### 5.1 Initial and ongoing costs

Designing, purchasing and implementing controls can be expensive. Costs may include hardware, software, specialist support, staff time and training. Controls also need maintenance, updates and periodic testing. A small business with limited resources may find it difficult to implement every desirable measure at once.

### 5.2 Complexity and usability

Additional security steps can make systems more complicated. For example, MFA improves account protection but adds steps to the login process. If controls are poorly designed, employees may find workarounds, share credentials or struggle to complete legitimate tasks.

### 5.3 Technical faults and availability

Security systems can contain bugs, be misconfigured or become unavailable. A faulty keycard reader could prevent authorised employees entering a work area. A network security device configured incorrectly could block legitimate business traffic. Organisations need support arrangements and tested fallback procedures.

### 5.4 False confidence

Having security controls does not mean an organisation is completely protected. Attackers may exploit unknown vulnerabilities, stolen credentials, human error or gaps between controls. Organisations must continue monitoring, testing and improving their security.

### 5.5 Dependence on people and correct configuration

A control may be technically sound but ineffective if permissions are excessive, cards are shared, updates are ignored or staff do not understand procedures. Security by design therefore needs to include people, processes and technology.

## 6. Case study: Alderwick Systems Ltd.

Alderwick Systems Ltd. is a fictional small-to-medium-sized company. It has an office, a restricted server room and staff who handle customer and employee information. Some employees work remotely and connect to company services over the internet.

The company is considering a keycard system for the main entrance and restricted areas. It also needs to protect its network and ensure employees understand their security responsibilities.

### 6.1 Keycard access: benefits

A keycard system can restrict entry to people whose cards have the correct permissions. Different permissions can be assigned to different roles, so not every employee needs access to every room. Access logs can record which card was used and when, helping the company review unusual activity.

Lost cards can be deactivated, reducing the period in which a missing card could be misused. When combined with visitor procedures, appropriate monitoring and secure internal system logins, keycards can form one layer of physical security.

### 6.2 Keycard access: limitations

A card can be lost, stolen or deliberately lent to another person. The system generally records the card used, not proof of the identity of the person holding it. Card sharing can therefore make access logs misleading.

Alderwick could reduce these risks by requiring employees not to share cards, providing a quick reporting route for lost cards, promptly deactivating missing cards, reviewing access logs and using additional verification for particularly sensitive areas. A second factor, such as a biometric check, may be appropriate for a high-security room, but it introduces extra cost, privacy considerations and maintenance requirements.

The system can also fail. A reader or central access-control service might stop recognising valid cards, disrupting work. The company should have a documented fallback process, such as identity checks by authorised staff. Emergency exits must remain safe and must not be obstructed by access controls.

### 6.3 Technical and human security

Keycards protect physical entry, but they do not by themselves protect information once someone is using a computer or connecting remotely. Alderwick should also consider network security, MFA for remote access, role-based permissions, encryption where appropriate, secure configuration, patching and logging.

Employee training is also important. Staff should know how to identify suspicious messages, protect credentials, report lost cards or devices and avoid sharing access. Training cannot eliminate human error, but it can reduce avoidable risks and help staff report incidents quickly.

## 7. Example risk assessment

The following table is an illustrative assessment for the fictional company. Ratings are indicative rather than the result of a formal measured risk assessment.

| Risk | Possible impact | Example controls |
|---|---|---|
| Lost or shared keycard | Unauthorised entry; unreliable access records | Prompt card deactivation, no-sharing policy, access-log reviews, extra verification for sensitive rooms |
| Phishing or stolen credentials | Unauthorised account access and data exposure | MFA, email filtering, staff training, reporting process |
| Network vulnerability | System compromise or business disruption | Secure configuration, patching, firewall rules, vulnerability management and monitoring |
| Access-control system failure | Staff unable to enter authorised areas; operational disruption | Maintenance, support arrangements and tested fallback procedures |
| Excessive user permissions | Staff access information unrelated to their role | Least privilege, role-based access control and regular access reviews |

A risk assessment should be reviewed when systems, staff roles, threats or business processes change. The organisation should prioritise controls based on likelihood, impact and available resources rather than assuming every risk is equally important.

## 8. Overall evaluation

The advantages of security by design are significant because security is considered before systems and processes become difficult or expensive to change. Early planning can reduce weaknesses, protect information and help maintain business operations. It also encourages organisations to combine physical, technical and human controls instead of relying on a single product.

However, security by design has costs and limitations. Initial implementation may be difficult for a small business, controls can inconvenience users, and technical faults or poor configuration can create new problems. Most importantly, security by design cannot guarantee that an attack will never succeed.

For Alderwick Systems Ltd., keycard access would be a useful improvement because it can restrict entry and provide an audit trail. Its effectiveness would depend on sound permissions, prompt deactivation of lost cards, staff compliance, maintenance and fallback arrangements. It should not be treated as a replacement for network security or employee training.

On balance, the advantages outweigh the disadvantages when controls are selected according to risk, implemented proportionately and maintained over time. A small organisation may need to introduce measures in stages, prioritising the risks that could cause the greatest harm. Network security may be a sensible early priority if the business relies on internet-connected systems and stores sensitive information, but physical access and staff awareness remain necessary parts of an overall security approach.

## 9. Conclusion and recommendations

Security by design is a proactive approach that builds security into systems, services and processes from the beginning. It can reduce risk, protect information, support business continuity and potentially avoid some of the costs associated with security incidents. Its disadvantages include initial and ongoing costs, complexity, usability issues and the possibility of technical failure.

I conclude that security by design is worthwhile because the organisation can identify and address risks earlier rather than relying only on recovery after an incident. However, it should not be viewed as a guarantee of complete protection.

For Alderwick Systems Ltd., I recommend that the company:

1. Assess its most important information, systems and physical assets, then prioritise risks by likelihood and impact.
2. Introduce network protections appropriate to its systems, including MFA for remote access, secure configuration, patching and monitoring.
3. Use keycards with role-appropriate permissions, a clear lost-card reporting process and regular access reviews.
4. Provide practical employee security awareness training and a simple process for reporting suspicious activity.
5. Maintain tested contingency and incident-response procedures so that a control failure or security incident does not cause avoidable disruption.

These recommendations combine physical, technical and human security and should be reviewed as the organisation changes.

---

## 10. References and further reading

- NCSC: https://www.ncsc.gov.uk/
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/

**Learner note:** The Alderwick Systems Ltd. case study is fictional and is used for learning purposes. The risk ratings and scenarios are illustrative.
