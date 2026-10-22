<html><head></head><body><h1><strong><span>noClick</span></strong></h1><h2><em><span>“Zero clicks. Full access.”</span></em></h2><p><strong><span>Subjects:</span></strong><span> Object-Oriented Programming, Databases, Computer Project, and Systems Analysis</span><br><strong><span>Teachers:</span></strong><span> Pablo Jasinski, Gonzalo Ledesma, and Emiliano Dorsi</span><br><strong><span>Student:</span></strong><span> Gonzalo Vattino</span><br><strong><span>Class and Division:</span></strong><span> 5th Year, Division 2</span><br><strong><span>Academic Year:</span></strong><span> 2026</span></p><div><hr></div><h1><span>1. Introduction</span></h1><p><span>Cybersecurity is often taught through documentation, isolated labs, or technical challenge platforms. Although these approaches allow students to learn tools and concepts, they frequently overlook the context in which attacks actually occur and how different disciplines interact.</span></p><p><strong><span>noClick</span></strong><span> proposes a different approach: learning cybersecurity through a video game in which the player must analyze situations, make decisions, and apply real concepts within scenarios inspired by documented real-world attacks, penetration tests, and social engineering.</span></p><p><span>The project seeks to combine entertainment and learning, allowing players to experience technical concepts using tools and procedures similar to those employed in real environments, but adapted to a progressive and fully simulated experience.</span></p><h2><span>1.1 General Objective</span></h2><p><span>To develop a 2D educational video game for PC with a top-down perspective that teaches real cybersecurity concepts through interactive challenges.</span></p><p><span>The project aims to:</span></p><ul><li><p><span>Encourage critical thinking.</span></p></li><li><p><span>Teach real technical concepts.</span></p></li><li><p><span>Connect physical and logical security.</span></p></li><li><p><span>Introduce tools used by cybersecurity professionals.</span></p></li><li><p><span>Promote security best practices.</span></p></li><li><p><span>Maintain a balance between entertainment and learning.</span></p></li></ul><h2><span>1.2 General Idea</span></h2><p><strong><span>noClick</span></strong><span> is an educational cybersecurity video game in which the player assumes the role of an attacker in a fully simulated environment, with the goal of understanding the attacker's logic, tools, and decision-making processes. Each level presents a scenario in which the player must observe the environment, identify vulnerabilities, and execute a simulated attack to understand how a real adversary operates.</span></p><p><span>The game does not aim merely to teach commands or tools. Instead, it seeks to develop a way of thinking based on analysis, observation, and problem-solving from the attacker's perspective, so that this knowledge can subsequently be applied to defense.</span></p><h2><span>1.3 Game Philosophy</span></h2><p><span>The name </span><strong><span>noClick</span></strong><span> represents the project's core philosophy: the most sophisticated attacks do not always depend on a victim clicking a link. In many cases, exploiting trust, a conversation, a misconfiguration, or an existing vulnerability is sufficient. The player learns that cybersecurity is not solely about computer tools, but also about understanding human behavior.</span></p><div><hr></div><h2><span>1.4 Project Identity</span></h2><p><strong><span>Name and slogan:</span></strong><span> </span><em><span>noClick: Zero clicks. Full access.</span></em></p><p><strong><span>Logo:</span></strong><span> A crossed-out mouse cursor representing three ideas: avoiding clicks because they can lead to infection, attacks that do not require the victim to click, and the modern concept of </span><em><span>zero-click attacks</span></em><span>.</span></p><p><br></p><p><br></p><p><span>The logo simultaneously represents:</span></p><ul><li><p><span>Do not click.</span></p></li><li><p><span>No need for the victim to click.</span></p></li><li><p><span>Solving problems through intelligence rather than force.</span></p></li><li><p><span>The modern concept of </span><em><span>zero-click attacks</span></em><span>.</span></p></li></ul><p><strong><span>Clarification regarding the slogan:</span></strong><span> The slogan </span><em><span>"Zero clicks. Full access."</span></em><span> is not an invitation to commit crimes, but a warning. It illustrates the potentially destructive impact of vulnerabilities and the importance of understanding them to protect systems. Full access represents the possible consequence of a security failure; the game teaches players how to recognize and prevent such failures.</span></p><h2><span>1.5 Simulation Environment and Ethical Framework</span></h2><p><span>All scenarios, devices, networks, vehicles, credentials, frequencies, and data represented in </span><strong><span>noClick</span></strong><span> are </span><strong><span>entirely fictional</span></strong><span>. The game simulates attacks against invented systems solely to study their behavior and learn how to defend them. No real system is compromised, exploited, or interacted with. The experience is purely educational and takes place within an isolated sandbox.</span></p><p><span>The player does not portray an auditor or a hired ethical hacker. Instead, the player assumes the role of an attacker within a simulated environment, with the goal of </span><strong><span>understanding the attacker's logic, tools, and decisions</span></strong><span>. This immersion in offensive thinking helps players anticipate and prevent attacks in real-world environments. Everything takes place within a fictional sandbox; no real system is compromised.</span></p><blockquote><p><span>"It is of vital importance to teach students to approach security challenges with a hacker's mindset in order to understand vulnerabilities and secure systems proactively."</span></p><p><strong><span>Source:</span></strong><span> </span><a href="https://ceur-ws.org/Vol-3949/paper16.pdf"><span>Ethical hacking skills development through the PentestHUB platform (p. 105)</span></a></p></blockquote><div><hr></div><h2><span>1.6 Justification for the Offensive Simulation Approach</span></h2><p><span>Effective cybersecurity cannot be achieved solely through checklists or compliance audits. It also requires a deep understanding of the adversary's logic, tools, and psychology. </span><strong><span>noClick</span></strong><span> adopts principles associated with the </span><strong><span>Red Team</span></strong><span> methodology, in which authorized teams simulate adversarial behavior against their own organizations to identify weaknesses that traditional security processes may fail to detect.</span></p><blockquote><p><span>"A Red Team exercise aims to simulate the behavior of an adversary or malicious actor whose purpose is to compromise an organization in its broadest definition: technology, people, and procedures."</span></p><p><strong><span>Source:</span></strong><span> </span><a href="https://www.tarlogic.com/es/blog/metodologias-red-team/"><span>What methodologies are commonly used in Red Team exercises? — Tarlogic</span></a><span> (Translated from Spanish)</span></p></blockquote><p><span>These sources support the value of </span><strong><span>studying and simulating adversarial techniques in isolated environments as part of modern cybersecurity defense</span></strong><span>. </span><em><span>noClick</span></em><span> does not promote criminal activity; it promotes </span><strong><span>situational awareness</span></strong><span>. By experiencing simulated attacks, players can better understand risks and the importance of mitigation, complementing the knowledge gained from conventional security guidance.</span></p><blockquote><p><span>"Adversary emulation replicates how threat actors actually behave: not only the techniques they use, but how they chain them, adapt to defenses, and pursue objectives through multi-stage campaigns."</span></p><p><strong><span>Source:</span></strong><span> </span><a href="https://scythe.io/library/cybersecurity-simulation-vs-adversary-emulation"><span>The Difference Between Cybersecurity Simulation vs. Cybersecurity Emulation — Scythe</span></a></p></blockquote><p><span>Each level functions like a play: the player assumes the role of an attacker, makes decisions, and observes the consequences. At the end, the curtain falls and the lesson is explained: what failed, how the vulnerability was exploited within the simulation, and, most importantly, </span><strong><span>how to prevent similar incidents in real-world systems</span></strong><span>. This structure provides an immersive experience without losing sight of the educational objective.</span></p><blockquote><p><span>"Experiential learning is the process whereby knowledge is created through the transformation of experience."</span></p><p><strong><span>Source:</span></strong><span> </span><a href="https://lup.lub.lu.se/student-papers/search/publication/9125333"><span>How to Educate an Organization in Working with Security Topics from a User Experience Perspective (p. 211)</span></a></p></blockquote><p><span>Turning the game into a security audit in which the player only selects corrective measures would undermine its intended gameplay and experiential learning approach. Cybersecurity education can benefit from </span><strong><span>experiencing risk within a safe environment</span></strong><span>, rather than relying exclusively on checklists. Just as a flight simulator teaches piloting through practice in a controlled environment, </span><em><span>noClick</span></em><span> teaches defensive thinking by allowing players to experience how an attacker operates within a simulation.</span></p><p><span>This approach complements Red Team practices by helping players understand security problems from an adversarial perspective. The game does not replace a professional security audit; it provides an additional educational tool for developing analytical skills and understanding the causes of security failures. By making failure part of the learning process, it encourages experimentation and reflection.</span></p><blockquote><p><span>"By reframing the process [the Mario effect], fear is removed from the equation and learning occurs more naturally."</span></p><p><strong><span>Source:</span></strong><span> </span><a href="https://hoxhunt.com/blog/gamified-cyber-security-training"><span>Does Gamified Cyber Security Training Actually Work? — Hoxhunt</span></a></p></blockquote><p><span>This statement suggests that designing learning as a game, as in </span><em><span>noClick</span></em><span>, can reduce the fear of making mistakes. Errors become opportunities to try again rather than purely negative outcomes. Players can focus on overcoming challenges and achieving objectives instead of worrying exclusively about failure. This can encourage curiosity, experimentation, and learning through repeated attempts.</span></p><div><hr></div><h1><span>2. Scope</span></h1><h2><span>2.1 Minimum Scope (Minimum Viable Product, MVP)</span></h2><p><span>The MVP consists of one complete level designed to validate the project's feasibility, the integration of entertainment and learning, the use of real cybersecurity concepts, and the potential for future expansion.</span></p><p><strong><span>MVP completion criteria:</span></strong><span> The MVP will be considered complete when the player can:</span></p><ul><li><p><span>Start a game from the main menu.</span></p></li><li><p><span>Complete the Parking level by identifying the vehicle, executing the simulated attack, obtaining the folder, and escaping.</span></p></li><li><p><span>Save the game manually.</span></p></li><li><p><span>Load a previously saved game.</span></p></li><li><p><span>Finish the level with either victory or defeat, depending on the level's conditions.</span></p></li><li><p><span>View a results screen displaying the score, learned concepts, and mitigation measures.</span></p></li></ul><h3><span>2.1.1 Level 1: Parking</span></h3><p><strong><span>Demonstration (simulated attack):</span></strong><span> Access information inside a car using a Software Defined Radio (SDR) device. The player explores a parking lot from a top-down perspective, identifies the target vehicle, waits for the owner to approach, and performs a simulated jamming or replay attack at the appropriate moment. Once inside the vehicle within the simulation, the player searches for and photographs a folder containing business information as proof of concept of the vulnerability.</span></p><p><strong><span>Concepts taught:</span></strong><span> Radio frequencies (313/315/433 MHz), Rolling Code, jamming versus replay attacks, and the relationship between physical access and cybersecurity.</span></p><p><strong><span>Main mechanics:</span></strong></p><ul><li><p><span>Identify the target vehicle by its license plate.</span></p></li><li><p><span>Observe the NPC's routine, including locking the vehicle and the subsequent two-minute waiting period.</span></p></li><li><p><span>Select between Jamming, which represents signal interference, and Replay, which represents the capture and retransmission of a signal.</span></p></li><li><p><span>Execute the simulated attack at the appropriate moment using a visual indicator.</span></p></li><li><p><span>Search for the folder inside the vehicle.</span></p></li><li><p><span>Escape without being detected.</span></p></li></ul><p><strong><span>Tools:</span></strong></p><ul><li><p><strong><span>Mobile device:</span></strong><span> Available in every level. Allows the player to consult mission objectives, access hints, scan objects, and take photographs.</span></p></li><li><p><strong><span>SDR device:</span></strong><span> Allows the player to adjust the frequency (313/315/433 MHz), select an attack mode (Jamming/Replay), and view a simplified frequency spectrum.</span></p></li></ul><p><strong><span>Interface and experience:</span></strong><span> Top-down view of the parking lot, a mobile device with a simulated touchscreen, an SDR with a simplified technical interface, visual and textual feedback, and automatic checkpoints.</span></p><p><strong><span>Victory and defeat conditions:</span></strong><span> Victory is achieved by obtaining the folder and escaping. Defeat occurs if the player selects the wrong frequency, fails the timing challenge, or triggers an alarm.</span></p><p><strong><span>Educational debrief:</span></strong><span> At the end of the level, the player receives an explanation of:</span></p><ul><li><p><strong><span>Simulated vulnerability:</span></strong><span> A vehicle access system whose implementation or handling of rolling codes permits an attack under the conditions represented in the game.</span></p></li><li><p><strong><span>Possible consequence:</span></strong><span> Unauthorized vehicle access and the potential theft of information.</span></p></li><li><p><strong><span>Recommended mitigation:</span></strong><span> Use secure, properly implemented access-control protocols, replay-resistant authentication, and appropriate protections against signal interference.</span></p></li><li><p><strong><span>Applied ethical principle:</span></strong><span> Responsible vulnerability disclosure helps protect users and systems.</span></p></li></ul><div><hr></div><h2><span>2.2 Desirable Scope</span></h2><p><span>The desirable scope expands the game with </span><strong><span>four additional levels</span></strong><span> that progressively introduce more complex concepts. Each level includes a simulated attack demonstration and an educational debrief.</span></p><h3><span>2.2.1 Level 2: Park</span></h3><p><strong><span>Demonstration:</span></strong><span> Simulated WPA/WPA2 handshake capture through a deauthentication scenario, generation of a custom password dictionary using OSINT clues, and a simulated brute-force attack.</span></p><p><strong><span>Educational debrief:</span></strong><span> The importance of strong passwords, the benefits of WPA3, monitoring for suspicious deauthentication activity, and implementing robust password policies.</span></p><h3><span>2.2.2 Level 3: Coffee Store</span></h3><p><strong><span>Demonstration:</span></strong><span> Interception of communications over a public network through simulated packet sniffing, a man-in-the-middle (MITM) scenario, exposure of credentials transmitted over unencrypted HTTP, and a phishing scenario involving a fraudulent access point (Evil Twin).</span></p><p><strong><span>Educational debrief:</span></strong><span> The importance of HTTPS, the appropriate use of VPNs on public networks, identifying fraudulent wireless networks, and developing safe browsing habits.</span></p><h3><span>2.2.3 Level 4: Clinic</span></h3><p><strong><span>Demonstration:</span></strong><span> Simulated physical infiltration into a clinic to place a device in the server room. The level combines RFID, lock picking, tailgating, and pretexting with stealth mechanics and guard avoidance.</span></p><p><strong><span>Educational debrief:</span></strong><span> Multi-factor authentication, physical access audits, social engineering awareness, and layered access-control policies.</span></p><h3><span>2.2.4 Level 5: Datacenter</span></h3><p><strong><span>Demonstration:</span></strong><span> Simulated infiltration into a high-security datacenter with tiered access zones (Yellow/Orange/Red). The scenario incorporates credential cloning, biometric access controls, and simulated data extraction using a USB Rubber Ducky.</span></p><p><strong><span>Educational debrief:</span></strong><span> Network segmentation, Data Loss Prevention (DLP), USB port monitoring, robust biometric access controls, and Zero Trust security principles.</span></p><div><hr></div><h2><span>2.3 Research Topics</span></h2><p><span>During development, the following technical and conceptual topics will be investigated to ensure the feasibility and quality of the final product.</span></p>
Topic | Reason
-- | --
libGDX | Main game framework. Its architecture, lifecycle, asset management, and 2D rendering system will be investigated.
Scene2D | The framework's UI system. It will be investigated for implementing menus, HUD elements, tools, and dialogs.
SQLite | Local persistent database. Its integration with Java and database schema versioning strategies will be investigated.
JDBC | Java-SQLite connectivity. Data access patterns, transactions, and exception handling will be investigated.
AI for assets | AI-based graphic generation tools. Workflows and limitations for creating 2D assets will be investigated.
Pixel art | Defined visual style. Sprite techniques, animations, and color palettes will be investigated.
Dialog systems | Narrative and NPC interaction. State machines and branching dialogue systems will be investigated.
Level design | Gameplay experience. Level design principles, player flow, and difficulty progression will be investigated.
Git | Version control. Workflows, branching strategies, and best practices will be investigated.
Sound and music | Immersion. Audio formats, sound libraries, and synchronization with game events will be investigated.
Dependency management | Project reproducibility. Gradle and library management will be investigated.
CI/CD | Build and test automation. Basic pipelines for Java projects will be investigated.
Technical documentation | Maintainability. Documentation generation tools and standards will be investigated.

<p><span>Future versions could incorporate a real GNU/Linux distribution running in a controlled environment to increase immersion, provided that the implementation remains isolated and appropriate for the project's educational objectives.</span></p><div><hr></div><h1><span>8. Conclusion</span></h1><p><strong><span>noClick</span></strong><span> proposes an approach to cybersecurity education through a video game that combines entertainment with technical rigor. The project integrates the four academic subjects and encourages independent research into relevant tools and technologies.</span></p><p><span>The MVP, consisting of the Parking level, validates the concept through simple gameplay mechanics built around cybersecurity concepts. The desirable scope expands the experience with four additional levels covering topics ranging from Wi-Fi security to physical infiltration scenarios in high-security environments.</span></p><p><span>The project's inspiration from </span><strong><span>Darknet Diaries</span></strong><span> helps anchor its levels in documented real-world incidents, making the learning experience contextual and memorable. A staged development plan, supported by tools such as Git, GitHub, and Notion, provides an organized and documented workflow.</span></p><p><span>The expected outcome is a functional, engaging, and technically rigorous educational video game that helps players develop analytical thinking, observation skills, and problem-solving abilities in cybersecurity.</span></p><div><hr></div><h1><span>9. Approval</span></h1><p><strong><span>Signature:</span></strong><span> _________________________</span></p><p><strong><span>Printed Name:</span></strong><span> _________________________</span></p><p><strong><span>Date:</span></strong><span> _________________________</span></p></body></html># **noClick**

## *“Zero clicks. Full access.”*

**Subjects:** Object-Oriented Programming, Databases, Computer Project, and Systems Analysis  
**Teachers:** Pablo Jasinski, Gonzalo Ledesma, and Emiliano Dorsi  
**Student:** Gonzalo Vattino  
**Class and Division:** 5th Year, Division 2  
**Academic Year:** 2026

---

# 1. Introduction

Cybersecurity is often taught through documentation, isolated labs, or technical challenge platforms. Although these approaches allow students to learn tools and concepts, they frequently overlook the context in which attacks actually occur and how different disciplines interact.

**noClick** proposes a different approach: learning cybersecurity through a video game in which the player must analyze situations, make decisions, and apply real concepts within scenarios inspired by documented real-world attacks, penetration tests, and social engineering.

The project seeks to combine entertainment and learning, allowing players to experience technical concepts using tools and procedures similar to those employed in real environments, but adapted to a progressive and fully simulated experience.

## 1.1 General Objective

To develop a 2D educational video game for PC with a top-down perspective that teaches real cybersecurity concepts through interactive challenges.

The project aims to:

- Encourage critical thinking.
- Teach real technical concepts.
- Connect physical and logical security.
- Introduce tools used by cybersecurity professionals.
- Promote security best practices.
- Maintain a balance between entertainment and learning.

## 1.2 General Idea

**noClick** is an educational cybersecurity video game in which the player assumes the role of an attacker in a fully simulated environment, with the goal of understanding the attacker's logic, tools, and decision-making processes. Each level presents a scenario in which the player must observe the environment, identify vulnerabilities, and execute a simulated attack to understand how a real adversary operates.

The game does not aim merely to teach commands or tools. Instead, it seeks to develop a way of thinking based on analysis, observation, and problem-solving from the attacker's perspective, so that this knowledge can subsequently be applied to defense.

## 1.3 Game Philosophy

The name **noClick** represents the project's core philosophy: the most sophisticated attacks do not always depend on a victim clicking a link. In many cases, exploiting trust, a conversation, a misconfiguration, or an existing vulnerability is sufficient. The player learns that cybersecurity is not solely about computer tools, but also about understanding human behavior.

---

## 1.4 Project Identity

**Name and slogan:** *noClick: Zero clicks. Full access.*

**Logo:** A crossed-out mouse cursor representing three ideas: avoiding clicks because they can lead to infection, attacks that do not require the victim to click, and the modern concept of *zero-click attacks*.

![noClick logo](https://github.com/GonzaStd/noClick/blob/main/.github/images/noClick-logo-small.jpeg?raw=true)

![noClick inverted logo](https://github.com/GonzaStd/noClick/blob/main/.github/images/noClick-logo-inverted-small.jpeg?raw=true)

The logo simultaneously represents:

- Do not click.
- No need for the victim to click.
- Solving problems through intelligence rather than force.
- The modern concept of *zero-click attacks*.

**Clarification regarding the slogan:** The slogan *"Zero clicks. Full access."* is not an invitation to commit crimes, but a warning. It illustrates the potentially destructive impact of vulnerabilities and the importance of understanding them to protect systems. Full access represents the possible consequence of a security failure; the game teaches players how to recognize and prevent such failures.

## 1.5 Simulation Environment and Ethical Framework

All scenarios, devices, networks, vehicles, credentials, frequencies, and data represented in **noClick** are **entirely fictional**. The game simulates attacks against invented systems solely to study their behavior and learn how to defend them. No real system is compromised, exploited, or interacted with. The experience is purely educational and takes place within an isolated sandbox.

The player does not portray an auditor or a hired ethical hacker. Instead, the player assumes the role of an attacker within a simulated environment, with the goal of **understanding the attacker's logic, tools, and decisions**. This immersion in offensive thinking helps players anticipate and prevent attacks in real-world environments. Everything takes place within a fictional sandbox; no real system is compromised.

> "It is of vital importance to teach students to approach security challenges with a hacker's mindset in order to understand vulnerabilities and secure systems proactively."
>
> **Source:** [[Ethical hacking skills development through the PentestHUB platform (p. 105)](https://ceur-ws.org/Vol-3949/paper16.pdf)](https://ceur-ws.org/Vol-3949/paper16.pdf)

---

## 1.6 Justification for the Offensive Simulation Approach

Effective cybersecurity cannot be achieved solely through checklists or compliance audits. It also requires a deep understanding of the adversary's logic, tools, and psychology. **noClick** adopts principles associated with the **Red Team** methodology, in which authorized teams simulate adversarial behavior against their own organizations to identify weaknesses that traditional security processes may fail to detect.

> "A Red Team exercise aims to simulate the behavior of an adversary or malicious actor whose purpose is to compromise an organization in its broadest definition: technology, people, and procedures."
>
> **Source:** [[What methodologies are commonly used in Red Team exercises? — Tarlogic](https://www.tarlogic.com/es/blog/metodologias-red-team/)](https://www.tarlogic.com/es/blog/metodologias-red-team/) (Translated from Spanish)

These sources support the value of **studying and simulating adversarial techniques in isolated environments as part of modern cybersecurity defense**. *noClick* does not promote criminal activity; it promotes **situational awareness**. By experiencing simulated attacks, players can better understand risks and the importance of mitigation, complementing the knowledge gained from conventional security guidance.

> "Adversary emulation replicates how threat actors actually behave: not only the techniques they use, but how they chain them, adapt to defenses, and pursue objectives through multi-stage campaigns."
>
> **Source:** [[The Difference Between Cybersecurity Simulation vs. Cybersecurity Emulation — Scythe](https://scythe.io/library/cybersecurity-simulation-vs-adversary-emulation)](https://scythe.io/library/cybersecurity-simulation-vs-adversary-emulation)

Each level functions like a play: the player assumes the role of an attacker, makes decisions, and observes the consequences. At the end, the curtain falls and the lesson is explained: what failed, how the vulnerability was exploited within the simulation, and, most importantly, **how to prevent similar incidents in real-world systems**. This structure provides an immersive experience without losing sight of the educational objective.

> "Experiential learning is the process whereby knowledge is created through the transformation of experience."
>
> **Source:** [[How to Educate an Organization in Working with Security Topics from a User Experience Perspective (p. 211)](https://lup.lub.lu.se/student-papers/search/publication/9125333)](https://lup.lub.lu.se/student-papers/search/publication/9125333)

Turning the game into a security audit in which the player only selects corrective measures would undermine its intended gameplay and experiential learning approach. Cybersecurity education can benefit from **experiencing risk within a safe environment**, rather than relying exclusively on checklists. Just as a flight simulator teaches piloting through practice in a controlled environment, *noClick* teaches defensive thinking by allowing players to experience how an attacker operates within a simulation.

This approach complements Red Team practices by helping players understand security problems from an adversarial perspective. The game does not replace a professional security audit; it provides an additional educational tool for developing analytical skills and understanding the causes of security failures. By making failure part of the learning process, it encourages experimentation and reflection.

> "By reframing the process [the Mario effect], fear is removed from the equation and learning occurs more naturally."
>
> **Source:** [[Does Gamified Cyber Security Training Actually Work? — Hoxhunt](https://hoxhunt.com/blog/gamified-cyber-security-training)](https://hoxhunt.com/blog/gamified-cyber-security-training)

This statement suggests that designing learning as a game, as in *noClick*, can reduce the fear of making mistakes. Errors become opportunities to try again rather than purely negative outcomes. Players can focus on overcoming challenges and achieving objectives instead of worrying exclusively about failure. This can encourage curiosity, experimentation, and learning through repeated attempts.

---

# 2. Scope

## 2.1 Minimum Scope (Minimum Viable Product, MVP)

The MVP consists of one complete level designed to validate the project's feasibility, the integration of entertainment and learning, the use of real cybersecurity concepts, and the potential for future expansion.

**MVP completion criteria:** The MVP will be considered complete when the player can:

- Start a game from the main menu.
- Complete the Parking level by identifying the vehicle, executing the simulated attack, obtaining the folder, and escaping.
- Save the game manually.
- Load a previously saved game.
- Finish the level with either victory or defeat, depending on the level's conditions.
- View a results screen displaying the score, learned concepts, and mitigation measures.

### 2.1.1 Level 1: Parking

**Demonstration (simulated attack):** Access information inside a car using a Software Defined Radio (SDR) device. The player explores a parking lot from a top-down perspective, identifies the target vehicle, waits for the owner to approach, and performs a simulated jamming or replay attack at the appropriate moment. Once inside the vehicle within the simulation, the player searches for and photographs a folder containing business information as proof of concept of the vulnerability.

**Concepts taught:** Radio frequencies (313/315/433 MHz), Rolling Code, jamming versus replay attacks, and the relationship between physical access and cybersecurity.

**Main mechanics:**

- Identify the target vehicle by its license plate.
- Observe the NPC's routine, including locking the vehicle and the subsequent two-minute waiting period.
- Select between Jamming, which represents signal interference, and Replay, which represents the capture and retransmission of a signal.
- Execute the simulated attack at the appropriate moment using a visual indicator.
- Search for the folder inside the vehicle.
- Escape without being detected.

**Tools:**

- **Mobile device:** Available in every level. Allows the player to consult mission objectives, access hints, scan objects, and take photographs.
- **SDR device:** Allows the player to adjust the frequency (313/315/433 MHz), select an attack mode (Jamming/Replay), and view a simplified frequency spectrum.

**Interface and experience:** Top-down view of the parking lot, a mobile device with a simulated touchscreen, an SDR with a simplified technical interface, visual and textual feedback, and automatic checkpoints.

**Victory and defeat conditions:** Victory is achieved by obtaining the folder and escaping. Defeat occurs if the player selects the wrong frequency, fails the timing challenge, or triggers an alarm.

**Educational debrief:** At the end of the level, the player receives an explanation of:

- **Simulated vulnerability:** A vehicle access system whose implementation or handling of rolling codes permits an attack under the conditions represented in the game.
- **Possible consequence:** Unauthorized vehicle access and the potential theft of information.
- **Recommended mitigation:** Use secure, properly implemented access-control protocols, replay-resistant authentication, and appropriate protections against signal interference.
- **Applied ethical principle:** Responsible vulnerability disclosure helps protect users and systems.

---

## 2.2 Desirable Scope

The desirable scope expands the game with **four additional levels** that progressively introduce more complex concepts. Each level includes a simulated attack demonstration and an educational debrief.

### 2.2.1 Level 2: Park

**Demonstration:** Simulated WPA/WPA2 handshake capture through a deauthentication scenario, generation of a custom password dictionary using OSINT clues, and a simulated brute-force attack.

**Educational debrief:** The importance of strong passwords, the benefits of WPA3, monitoring for suspicious deauthentication activity, and implementing robust password policies.

### 2.2.2 Level 3: Coffee Store

**Demonstration:** Interception of communications over a public network through simulated packet sniffing, a man-in-the-middle (MITM) scenario, exposure of credentials transmitted over unencrypted HTTP, and a phishing scenario involving a fraudulent access point (Evil Twin).

**Educational debrief:** The importance of HTTPS, the appropriate use of VPNs on public networks, identifying fraudulent wireless networks, and developing safe browsing habits.

### 2.2.3 Level 4: Clinic

**Demonstration:** Simulated physical infiltration into a clinic to place a device in the server room. The level combines RFID, lock picking, tailgating, and pretexting with stealth mechanics and guard avoidance.

**Educational debrief:** Multi-factor authentication, physical access audits, social engineering awareness, and layered access-control policies.

### 2.2.4 Level 5: Datacenter

**Demonstration:** Simulated infiltration into a high-security datacenter with tiered access zones (Yellow/Orange/Red). The scenario incorporates credential cloning, biometric access controls, and simulated data extraction using a USB Rubber Ducky.

**Educational debrief:** Network segmentation, Data Loss Prevention (DLP), USB port monitoring, robust biometric access controls, and Zero Trust security principles.

---

## 2.3 Research Topics

During development, the following technical and conceptual topics will be investigated to ensure the feasibility and quality of the final product.

| Topic | Reason |
| :--- | :--- |
| libGDX | Main game framework. Its architecture, lifecycle, asset management, and 2D rendering system will be investigated. |
| Scene2D | The framework's UI system. It will be investigated for implementing menus, HUD elements, tools, and dialogs. |
| SQLite | Local persistent database. Its integration with Java and database schema versioning strategies will be investigated. |
| JDBC | Java-SQLite connectivity. Data access patterns, transactions, and exception handling will be investigated. |
| AI for assets | AI-based graphic generation tools. Workflows and limitations for creating 2D assets will be investigated. |
| Pixel art | Defined visual style. Sprite techniques, animations, and color palettes will be investigated. |
| Dialog systems | Narrative and NPC interaction. State machines and branching dialogue systems will be investigated. |
| Level design | Gameplay experience. Level design principles, player flow, and difficulty progression will be investigated. |
| Git | Version control. Workflows, branching strategies, and best practices will be investigated. |
| Sound and music | Immersion. Audio formats, sound libraries, and synchronization with game events will be investigated. |
| Dependency management | Project reproducibility. Gradle and library management will be investigated. |
| CI/CD | Build and test automation. Basic pipelines for Java projects will be investigated. |
| Technical documentation | Maintainability. Documentation generation tools and standards will be investigated. |

---

# 3. Subject Integration

## 3.1 Object-Oriented Programming

**Language Version and Development Kit:** [[Java 21 LTS](https://www.oracle.com/java/technologies/downloads/#jdk21-windows)](https://www.oracle.com/java/technologies/downloads/#jdk21-windows)  
**Framework:** [[libGDX 1.14.2](https://github.com/libgdx/libgdx/releases/tag/1.14.2)](https://github.com/libgdx/libgdx/releases/tag/1.14.2)  
**IDE:** [[IntelliJ IDEA](https://www.jetbrains.com/idea/download/)](https://www.jetbrains.com/idea/download/)

The following concepts will be applied:

- Classes.
- Objects.
- Encapsulation.
- Inheritance.
- Polymorphism.
- Interfaces.

The game's logic will manage character behavior, level events, and the consequences of the player's decisions.

> The detailed UML diagram will be developed during the project's design phase.

---

## 3.2 Databases

**Database engine:** SQLite (local `.db` file)  
**Connection:** JDBC using the URL `jdbc:sqlite:game_data.db`

The SQLite database will run locally alongside the video game, without requiring a separate database server.

### 3.2.1 Main Tables and Fields

| Table | Fields | Description |
| :--- | :--- | :--- |
| **Player** | `id` (PK), `name`, `current_level`, `total_points`, `total_time_seconds`, `last_connection`, `games_completed` | Player profile. Loaded when the player logs in or creates a game. Saved when exiting or completing a level. |
| **Missions** | `id` (PK), `player_id` (FK), `level` (1–5), `completed` (0/1), `score`, `attempts`, `stars` (0–3), `time_seconds`, `completion_date` | Progress for each level and player. Loaded when starting a level. Saved upon completion or failure. |
| **Inventory** | `id` (PK), `player_id` (FK), `tool_name`, `unlocked` (0/1), `remaining_uses` (NULL if unlimited) | Player's tools. Loaded when starting a game. Saved after unlocking or using a tool. |
| **Achievements** | `id` (PK), `player_id` (FK), `achievement_id` (1–20), `unlocked` (0/1), `unlock_date` | Achievements obtained. Loaded when logging in. Saved when an achievement is unlocked. |
| **Statistics** | `id` (PK), `player_id` (FK), `total_attempts`, `total_successes`, `levels_completed`, `average_time`, `total_findings`, `total_errors` | Overall performance. Loaded when logging in. Updated upon completion of each level. |
| **Configuration** | `id` (PK), `player_id` (FK), `volume` (0–100), `subtitles` (0/1), `notifications` (0/1), `difficulty` ('easy'/'normal'/'hard') | Player preferences. Loaded when logging in. Saved whenever an option changes. |
| **History** | `id` (PK), `player_id` (FK), `event`, `detail`, `date_time`, `related_level` (NULL if global) | Record of relevant events. Loaded when the player views the history. Saved whenever a relevant event occurs. |
| **Concepts** | `id` (PK), `player_id` (FK), `concept_id`, `discovered` (0/1), `discovery_level`, `discovery_date` | Personal educational glossary. Loaded when logging in. Saved when a new concept is discovered. |

### 3.2.2 CRUD Operations

- **Initialization:** When the game starts, all tables are created with their schemas if the database does not already exist.
- **Loading:** When the player selects "Continue," their profile and progress are loaded. When a level starts, the data associated with that level is loaded.
- **Automatic saving:** Every five minutes, upon completing a level, and when changing levels.
- **Manual saving:** When the player selects "Save" from the pause menu.
- **Updating:** When tools are used, the Inventory table is updated. When objectives are completed, Missions is updated. When achievements are unlocked, Achievements is updated. Configuration changes also trigger updates.
- **Deletion:** Only complete game deletion is permitted. The player can delete the entire game profile from the main menu, triggering cascading deletion of associated records through `player_id`.

### 3.2.3 Relationships

| Source Table | Relationship | Target Table | Description |
| :--- | :--- | :--- | :--- |
| Player | 1 → M | Missions | A player has mission records for each level. |
| Player | 1 → M | Inventory | A player can possess multiple tools. |
| Player | 1 → M | Achievements | A player can unlock multiple achievements. |
| Player | 1 → 1 | Statistics | A player has one statistics record. |
| Player | 1 → 1 | Configuration | A player has one configuration record. |
| Player | 1 → M | History | A player can have multiple recorded events. |
| Player | 1 → M | Concepts | A player has a personal glossary of concepts. |

**Referential integrity:** All foreign keys (`player_id`) reference `Player(id)`. When a player profile is deleted, all associated records are deleted through cascading operations.

### 3.2.4 Loading and Saving Events

| Event | Action | Data Involved |
| :--- | :--- | :--- |
| Game startup | Load | General configuration |
| Profile selection | Load | Player, Statistics, Achievements, Inventory, Configuration |
| Level startup | Load | Missions for the selected level, Concepts |
| Tool usage | Save | Inventory (`remaining_uses`) |
| Concept discovery | Save | Concepts (`discovered = 1`) |
| Configuration change | Save | Configuration |
| Level completion | Save | Missions, Statistics, Achievements, Player (`total_points`) |
| Manual save | Save | All data associated with the active profile |
| Automatic save | Save | All data associated with the active profile, every five minutes |
| Game termination | Save | All data associated with the active profile |

## 3.3 Computer Project

Planning, organization, and documentation of the development process, including the definition of objectives and scope, identification of functional and non-functional requirements, planning of development stages, technical documentation, version control using Git, and product validation and quality assurance (QA).

## 3.4 Systems Analysis

Identification of actors and use cases, requirements analysis, modeling of the system's overall behavior, modular component design, definition of interactions, and evaluation of implementation alternatives. A user manual containing instructions and a glossary will also be developed.

---

# 4. Video Game Description

## 4.1 Gameplay Progression

A game session begins with the selection of a mission from the level map. The player then receives a briefing explaining the mission's objective and context.

The player explores the environment from a top-down perspective, observes the surroundings, and identifies relevant elements such as vehicles, NPCs, access points, and objects. Information is gathered using the mobile device through scanning and photography. Depending on the level, the player also uses the available tools, such as the SDR, simulated terminal, or RFID cloner.

The player must solve the level's main challenge by executing the simulated attack at the appropriate moment. Finally, the player must escape the scenario without being detected.

Upon completing the level, the player receives an evaluation containing the score, statistics, learned concepts, and, most importantly, **guidance on how to prevent and mitigate the simulated attack in real-world systems**.

## 4.2 General Mechanics

**Recurring mechanics:** Top-down movement and exploration, observation and reconnaissance, interaction with objects and NPCs, tool usage, simulated attack scenarios, and educational feedback.

### 4.2.1 Tool System (Minecraft-Style Hotbar)

| Tool | Levels | Usage |
| :--- | :--- | :--- |
| Mobile device | All | Mission objectives, hints, scanner, camera |
| SDR | 1 | Simulated jamming and replay |
| Simulated terminal | 2, 3, 5 | Predefined commands |
| Sniffer | 3 | Packet capture and filtering |
| RFID cloner | 4, 5 | Simulated card copying |
| Lockpick | 4, 5 | Simulated lock opening |
| Pwn Plug | 4 | Simulated device placement |
| USB Rubber Ducky | 5 | Simulated data extraction |

### 4.2.2 Hint System

Three progressive hint levels are available:

1. General guidance.
2. Tool-specific guidance.
3. Step-by-step guidance.

Using hints incurs a small score penalty.

### 4.2.3 Victory and Defeat

**Victory:**

Each mission includes primary and secondary objectives.

The mission ends successfully when the primary objective is completed, which involves executing the simulated attack and obtaining the proof of concept.

Secondary objectives award additional points.

**Defeat:**

The player can fail if they:

- Are detected.
- Lose track of the objective.
- Exhaust critical opportunities.
- Trigger security measures.

### 4.2.4 Exploration

Scenarios can be explored freely from a top-down perspective.

Relevant information will not always be explicitly marked.

Players must observe behavior, interpret clues, and establish connections between pieces of information.

### 4.2.5 Decision-Making

Some actions have consequences.

Choosing one path may facilitate or complicate subsequent stages of the mission.

## 4.3 Dynamics and Difficulty Curve

| Level | Demonstration (Simulated Attack) | Difficulty |
| :--- | :--- | :--- |
| Parking | Simulated RollJam attack against a vehicle access system. | Low |
| Park | WPA/WPA2 handshake capture and simulated brute-force attack. | Low–Medium |
| Coffee Store | MITM interception and credential exposure. | Medium |
| Clinic | Simulated physical access-control bypass involving RFID and lock picking. | Medium–High |
| Datacenter | Simulated data exfiltration from critical infrastructure. | High |

**Estimated total playtime:** 75–95 minutes.

---

## 4.4 Controls

The character moves freely around the environment from a top-down perspective using the keyboard. Interactions are performed using the keyboard and mouse.

| Action | PC Controls |
| :--- | :--- |
| Move | WASD / Arrow keys |
| Look | Mouse |
| Interact | E / Left mouse button |
| Open tools | Tab / Click an icon |
| Execute | Enter / Click |
| Pause | Escape |

**Accessibility:** Subtitles and on-screen reminders.

---

## 4.5 Sketches

The following sections present conceptual wireframes of the main visual elements.

### 4.5.1 Main Menu

The background features an animated frequency spectrum and network nodes. Menu options are presented in a terminal-style format.

![Main menu](https://github.com/GonzaStd/noClick/blob/main/.github/images/main-menu.png?raw=true)

```text
> NEW GAME
> CONTINUE
> OPTIONS
> GLOSSARY
> CREDITS
> EXIT
```

### 4.5.2 Level Map

An aerial view of a city featuring buildings representing each level. Completed levels appear in green, available levels in blue, and locked levels in gray. Connections between levels indicate progression.

![Level map](https://github.com/GonzaStd/noClick/blob/main/.github/images/levels-map.png?raw=true)

### 4.5.3 HUD (In-Game Interface)

- **Upper-left corner:** Mission objective displayed as text.
- **Bottom center:** Tool hotbar containing the mobile device and level-specific tools.
- **Upper-right corner:** Minimap showing NPCs and points of interest.
- **Bottom-right corner:** Stealth indicator (green/yellow/red) and current status.
- **Center:** Feedback messages indicating success or failure.

### 4.5.4 Parking Level

A top-down view of the parking lot containing vehicles, NPCs, pillars, and shaded areas. The player is represented by a character carrying a backpack and a device.

### 4.5.5 Mobile Device

A simulated touchscreen interface with the following sections:

- **Mission:** Objectives displayed with checkboxes.
- **Hints:** Three progressive hint levels.
- **Scanner:** Credential, barcode, and license plate scanning.
- **Camera:** Viewfinder with a capture button.

### 4.5.6 SDR Device

![SDR device](https://github.com/GonzaStd/noClick/blob/main/.github/images/sdr-device.png?raw=true)

A simplified technical interface containing:

- Frequency selector (313/315/433 MHz).
- Frequency spectrum display.
- Mode selector (Jamming/Replay).
- Execution button.
- Event log.

### 4.5.7 Results Screen

The results screen displays:

- Score (0–1000).
- Stars (1–3).
- Statistics, including completion time.
- **Identified vulnerability**, such as an inadequately protected rolling-code implementation.
- **Possible consequence**, such as unauthorized access to sensitive information.
- **Recommended mitigation**, such as adopting secure authentication and replay-resistant protocols.
- **Applied ethical principle**, such as responsible vulnerability disclosure.
- List of learned concepts.
- Newly unlocked achievements, when applicable.
- Buttons: "Next Level" and "Retry."
- **Ethical reminder:**

  > Remember: These techniques should only be applied in explicitly authorized environments or to systems you own. Ethical cybersecurity protects systems and users rather than harming them.

---

# 5. Planning

## 5.1 Work Strategies

Since this is an individual project, all research, design, programming, documentation, and testing tasks will be carried out by a single team member. Development will be organized using Git, GitHub, and Notion.

**Management criteria:**

- **Strict prioritization:** "First make it work, then make it look good."
- **Iterative development:** Each stage produces a functional deliverable.
- **Continuous documentation:** Documentation is written alongside development.
- **Regular testing:** Each feature is tested immediately after implementation.
- **Weekly sprints:** Each sprint has specific objectives.

## 5.2 Roadmap

| Stage | Objective | Duration |
| :--- | :--- | :--- |
| Research | Define technologies and architecture | 1 week |
| Foundation | Configure the Java/libGDX project and Git | 1 week |
| MVP — Core | Menu, map, movement, and Level 1 | 3 weeks |
| MVP — Tools | SDR, simulated jamming/replay, and mobile device | 2 weeks |
| MVP — Polish | Sound, hints, and basic SQLite saving | 2 weeks |
| Validation | Testing and feedback | 1 week |
| Expansion | Levels 2, 3, 4, and 5 | 6 weeks |
| Persistence | Complete SQLite implementation | 1 week |
| Final polish | Art, sound, achievements, and documentation | 2 weeks |

**Estimated total duration:** 19 weeks, approximately five months.

## 5.3 Version Control

**Git + GitHub**, using a simplified Git Flow workflow:

- `main`: Stable releases.
- `develop`: Integration branch.
- `feature/*`: New features.
- `hotfix/*`: Urgent fixes.

**Conventional Commits:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, and `chore`.

## 5.4 Notion Project Management

**Structure:** Dashboard, Roadmap, Current Sprint, Backlog, Technical Documentation, Design, Research Notes, and Testing.

**Task statuses:** Backlog → Prioritized → In Progress → Under Review → Completed → Blocked.

---

# 6. Inspiration

The primary source of inspiration for **noClick** is the podcast **Darknet Diaries**, hosted by Jack Rhysider. It serves as the project's main narrative, technical, and educational reference. Its focus on real-world hacking stories informs the design of the levels: each scenario draws on documented incidents, presents the human context behind the attack, explains the underlying technical concepts, and introduces tools within a meaningful narrative.

**Episode-to-level mapping:**

| Level | Key Episodes |
| :--- | :--- |
| Parking | #82 "RollJam", #113 "The Jeep Hack" |
| Park | #10 "Xbox Underground", #116 "The Pizza Problem" |
| Coffee Store | #28 "Beirut Bank Job", #64 "The Spy" |
| Clinic | #75 "Black Duck Eggs", #89 "Just Visiting" |
| Datacenter | #135 "Stuxnet", #89 "Just Visiting" |

**Other influences:**

| Source | Influence |
| :--- | :--- |
| Mr. Robot | Hacker aesthetics and atmosphere of tension |
| Watch Dogs | Mobile device as a gameplay tool |
| Grey Hack | Simulated terminal and technical realism |
| Hacknet | Narrative structure and progression |

---

# 7. Contributions

## 7.1 Technical Realism

One of the project's main contributions is the incorporation of real cybersecurity concepts into an educational gameplay experience. Although the game simplifies certain procedures to preserve playability, it represents authentic tools and techniques within controlled simulations.

| Tool/Technique | Use in the Game |
| :--- | :--- |
| GNU/Linux terminal (bash/sh) | Execution of simulated commands |
| Wi-Fi networks | Simulated handshake capture and deauthentication scenarios |
| SDR (Software Defined Radio) | Simulated jamming and replay scenarios in Parking |
| Sniffing and ARP spoofing | Simulated interception in Coffee Store |
| RFID and cloning | Simulated physical access in Clinic and Datacenter |
| Lock picking | Simulated lock bypass |
| OSINT | Gathering clues for simulated password dictionaries |
| Rolling Code | Vehicle access-control security systems |

Future versions could incorporate a real GNU/Linux distribution running in a controlled environment to increase immersion, provided that the implementation remains isolated and appropriate for the project's educational objectives.

---

# 8. Conclusion

**noClick** proposes an approach to cybersecurity education through a video game that combines entertainment with technical rigor. The project integrates the four academic subjects and encourages independent research into relevant tools and technologies.

The MVP, consisting of the Parking level, validates the concept through simple gameplay mechanics built around cybersecurity concepts. The desirable scope expands the experience with four additional levels covering topics ranging from Wi-Fi security to physical infiltration scenarios in high-security environments.

The project's inspiration from **Darknet Diaries** helps anchor its levels in documented real-world incidents, making the learning experience contextual and memorable. A staged development plan, supported by tools such as Git, GitHub, and Notion, provides an organized and documented workflow.

The expected outcome is a functional, engaging, and technically rigorous educational video game that helps players develop analytical thinking, observation skills, and problem-solving abilities in cybersecurity.

---

# 9. Approval

**Signature:** _________________________

**Printed Name:** _________________________

**Date:** _________________________