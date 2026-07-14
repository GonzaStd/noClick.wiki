# 1. Introduction

Cybersecurity is often taught through documentation, isolated labs, or technical challenge platforms. Although these approaches allow learning tools and concepts, they frequently overlook the context in which attacks actually occur and how different disciplines interact.

**noClick** proposes a different approach: learning cybersecurity through a video game where the player must analyze situations, make decisions, and apply real concepts within scenarios inspired by documented real-world attacks, penetration tests, and social engineering.

The project seeks to combine entertainment and learning, allowing the player to experience technical concepts using tools and procedures similar to those used in real environments, but adapted to a progressive and fully simulated experience.

## 1.1 General Objective

To develop a 2D educational video game with a top-down perspective (top-down view) for PC that allows learning real cybersecurity concepts through interactive challenges.

The project aims to:

- Encourage critical thinking.
- Teach real technical concepts.
- Relate physical and logical security.
- Present professionally used tools.
- Promote good practices.
- Maintain a balance between entertainment and learning.

## 1.2 General Idea

**noClick** is an educational cybersecurity video game where the player assumes the role of an attacker in a fully simulated environment, with the goal of understanding its logic, its tools, and its decisions. Each level presents a scenario where the player must observe the environment, identify vulnerabilities, and execute a simulated attack to understand how a real adversary operates.

The game does not intend to merely teach commands or tools, but to develop a way of thinking based on analysis, observation, and problem-solving from the attacker's perspective, in order to then apply that knowledge in defense.

## 1.3 Game Philosophy

The name **noClick** represents the project's core philosophy: the most sophisticated attacks do not always depend on the victim clicking a link. In many cases, it is enough to exploit trust, a conversation, a misconfiguration, or an existing vulnerability. The player understands that cybersecurity is not solely about computer tools, but also about understanding human behavior.

<div style="page-break-after: always;"></div>

## 1.4 Project Identity

**Name and slogan:** *noClick: Zero clicks. Full access.*

**Logo:** A crossed-out mouse cursor that conveys: do not click (as it is one of the easiest ways to get infected), no need for the victim to click (more sophisticated attack), and the modern concept of *Zero-Click*.

![noClick-logo-small](https://github.com/GonzaStd/noClick/blob/main/.github/images/noClick-logo-small.jpeg?raw=true)
![noClick-logo-inverted-small](https://github.com/GonzaStd/noClick/blob/main/.github/images/noClick-logo-inverted-small.jpeg?raw=true)

It simultaneously represents:

- Do not click.
- No need for the victim to click.
- Solving problems through intelligence rather than force.
- The modern concept of *Zero-Click* attacks.

**Clarification on the slogan:** The slogan *"Zero clicks. Full access."* is not an invitation to commit crimes, but a warning: it demonstrates the destructive power of vulnerabilities and why it is imperative to know them in order to protect oneself. Full access is the consequence of a failure; the game teaches how to avoid it.

## 1.5 Simulation Environment and Ethical Framework

All scenarios, devices, networks, vehicles, credentials, frequencies, and data represented in **noClick** are **completely fictitious**. The game simulates attacks on invented systems solely for the purpose of studying their operation and learning how to defend them. No real system is compromised, violated, or interacted with. The experience is purely educational and occurs within an isolated sandbox.

The player does not portray an auditor or an ethical hacker hired for a job. They portray a real attacker in a simulated environment, with the goal of **understanding their logic, their tools, and their decisions**. This immersion in the offensive mindset is the only way to anticipate and prevent attacks in the real world. Everything happens within a fictitious sandbox; no real system is compromised.

> "It is of vital importance to teach students to approach security challenges with a hacker's mindset in order to understand vulnerabilities and secure systems in a preventive manner."
> — **Source:** [Ethical hacking skills development through the PentestHUB platform (p. 105)](https://ceur-ws.org/Vol-3949/paper16.pdf)

<div style="page-break-after: always;"></div>

## 1.6 Justification for the Offensive Simulation Approach

Effective cybersecurity is not achieved solely through checklists or compliance audits; it is achieved by deeply understanding the adversary's logic, tools, and psychology. **noClick** adopts the **Red Team** methodology, widely recognized by international bodies, where authorized teams simulate real attacks against their own organizations to identify gaps that traditional processes do not detect.

> "A Red Team exercise aims to simulate the behavior of an adversary or malicious actor whose purpose is to compromise an organization in its broadest definition: technology, people, and procedures."
> — **Source:** [What methodologies are commonly used in Red Team exercises? - Tarlogic](https://www.tarlogic.com/es/blog/metodologias-red-team/) (Translated from Spanish)

These sources validate that **studying, simulating, and executing (in isolated environments) an attacker's techniques is the cornerstone of modern defense**. *noClick* does not promote crime; it promotes **situational intelligence**. By experiencing the attack in the simulator, the player internalizes the risk and understands the urgency of mitigations, something that a mere reading of best practices would never achieve.

> "Adversary emulation replicates how threat actors actually behave: not only the techniques they use, but how they chain them, adapt to defenses, and pursue objectives through multi-stage campaigns."
> — **Source:** [The Difference Between Cybersecurity Simulation vs Cybersecurity Emulation - Scythe.io](https://scythe.io/library/cybersecurity-simulation-vs-adversary-emulation)

Each level functions like a play: the player plays the role of an attacker, makes their decisions, and sees the consequences. But at the end, the curtain falls and the lesson is explained: what failed, how it was exploited, and most importantly, **how to prevent that from happening in reality**. This structure allows for total immersion without losing sight of the educational objective.

> "Experiential learning is the process whereby knowledge is created through the transformation of experience."
> — **Source:** [How to Educate an Organization in Working with Security Topics from a User Experience Perspective (p. 211)](https://lup.lub.lu.se/student-papers/search/publication/9125333)

Turning the game into a security audit —where the player only selects corrective measures— would destroy its playful purpose and pedagogical effectiveness. Cybersecurity is not learned by reading control lists; it is learned by **experiencing risk** in a safe environment. Just as a flight simulator does not teach piloting by reading manuals, but by flying (and crashing) in a controlled environment, *noClick* teaches defense by **letting the player feel how an attacker operates**.

<div style="page-break-after: always;"></div>

This methodology is validated by Red Team practice: the best defenders are those who have trained their minds on the offensive side. The game does not replace an audit; it **complements** it, forming professionals who understand the problem from the root. The game does not promote crime, but **situational intelligence**, allowing learning to occur naturally by removing the fear of failure.

> "By reframing the process [Mario effect], fear is removed from the equation and learning occurs more naturally."
> — **Source:** [Does Gamified Cyber Security Training Actually Work? - Hoxhunt](https://hoxhunt.com/blog/gamified-cyber-security-training)
>
> This phrase means that by designing learning as a game (as in noClick), the fear of making mistakes is reduced because errors are not experienced as failures, but as valid attempts within a playful dynamic. This allows the person to focus on overcoming challenges and achieving goals (like rescuing the princess in Mario Bros), rather than worrying about failing. With no emotional punishment, the brain becomes more open, relaxed, and receptive, allowing for more fluid learning, curiosity, and retention, just as naturally occurs when we play for fun.

---

# 2. Scope

## 2.1 Minimum Scope (Minimum Viable Product, MVP)

The MVP includes a single complete level that validates the concept's viability, the integration between entertainment and learning, the use of real cybersecurity concepts, and the potential for expansion.

**MVP completion criteria:** It will be considered finished when the player can:
- Start a game from the main menu.
- Complete the Parking level (identify vehicle, execute attack, obtain folder, escape).
- Save the game manually.
- Load a saved game.
- Finish with victory or defeat according to the level's conditions.
- View a results screen with score, learned concepts, and mitigation measures.

### 2.1.1 Level 1: Parking

**Demonstration (simulated attack):** Access information inside a car using an SDR (*Software Defined Radio*) device. The player traverses the parking lot in top-down view, identifies the target vehicle, waits for the owner to approach, and executes a Jamming or Replay attack at the right moment. Once inside, they search for and photograph a folder containing business information as a proof of concept of the vulnerability.

**Concepts taught:** Radio frequencies (313/315/433 MHz), Rolling Code, Jamming vs Replay, physical access in cybersecurity.

**Main mechanics:**
- Identification of the target vehicle by license plate.
- Observation of the NPC's routine (locking, 2-minute wait, unlocking).
- Selection between Jamming (inhibit signal) or Replay (capture and replay).
- Execution at the right moment with visual indicator.
- Searching for the folder inside the vehicle.
- Escaping without being detected.

**Tools:**
- **Mobile device:** Universal across all levels. Allows consulting mission, hints, scanning, and photographing.
- **SDR device:** Allows adjusting frequency (313/315/433 MHz), selecting attack (Jamming/Replay), and viewing simplified spectrum.

**Interface and experience:** Top-down view of the parking lot. Mobile device with simulated touchscreen. SDR with simplified technical interface. Visual and textual feedback. Automatic checkpoints.

**Victory/defeat conditions:** Victory by obtaining the folder and escaping. Defeat if the wrong frequency is chosen, timing is failed, or an alarm is triggered.

**Educational debrief (at level end):** The player receives a detailed explanation of:
- **Exploited vulnerability:** Rolling Code vulnerable to replay attack.
- **Possible consequence:** Unauthorized vehicle access and information theft.
- **Recommended mitigation:** Update to protocols with asymmetric encryption, implement shorter time-windows.
- **Applied ethical principle:** Responsible disclosure of vulnerabilities protects users.

---

<div style="page-break-after: always;"></div>

## 2.2 Desirable Scope

Expansion with **four additional levels** that progressively introduce more complex concepts, each with its corresponding attack demonstration and educational debrief.

### 2.2.1 Level 2: Park
**Demonstration:** Capture of WPA/WPA2 handshake via deauthentication attack, generation of custom dictionary using OSINT clues, and brute-force attack.
**Educational debrief:** Importance of complex passwords, use of WPA3, monitoring for deauthentication attacks, implementation of robust password policies.

### 2.2.2 Level 3: Coffee Store
**Demonstration:** Interception of communications on a public network via sniffing, MITM attack, extraction of HTTP credentials, and phishing with Evil Twin.
**Educational debrief:** Mandatory use of HTTPS, implementation of VPN on public networks, detection of fraudulent networks, education in safe browsing habits.

### 2.2.3 Level 4: Clinic
**Demonstration:** Physical infiltration into a clinic to plant a device in the server room. Combines RFID, lock picking, tailgating, and pretexting with stealth and guard evasion.
**Educational debrief:** Multi-factor authentication, physical access auditing, social engineering training, layered access control policies.

### 2.2.4 Level 5: Datacenter
**Demonstration:** Infiltration into a high-security datacenter with tiered access zones (Yellow/Orange/Red). Requires credential cloning, biometrics, and data extraction with USB Rubber Ducky.
**Educational debrief:** Network segmentation, Data Loss Prevention (DLP), USB port monitoring, advanced biometrics, zero trust policies.

---

<div style="page-break-after: always;"></div>

## 2.3 Research Topics

During the project development, the following technical and conceptual topics will be investigated to ensure the viability and quality of the final product:

| Topic | Reason |
| :--- | :--- |
| LibGDX | Main game engine. Its architecture, lifecycle, asset management, and 2D rendering system will be investigated. |
| Scene2D | The framework's UI system. It will be investigated to implement menus, HUD, tools, and dialogs. |
| SQLite | Local persistent database. Its integration with Java and schema versioning strategies will be investigated. |
| JDBC | Java-SQLite connection. Data access patterns, transactions, and exception handling will be investigated. |
| AI for assets | AI graphic generation tools. Workflows and limitations for 2D assets will be investigated. |
| Pixel art | Defined visual style. Sprite techniques, animations, and color palettes will be investigated. |
| Dialog systems | Narrative and NPC interaction. State machines and branching systems will be investigated. |
| Level design | Gameplay experience. Level design principles, player flow, and difficulty curve will be investigated. |
| Git | Version control. Workflows, branching strategies, and best practices will be investigated. |
| Sound and music | Immersion. Audio formats, sound libraries, and synchronization with game events will be investigated. |
| Dependency management | Project reproducibility. Gradle and library management will be investigated. |
| CI/CD | Build and test automation. Basic pipelines for Java projects will be investigated. |
| Technical documentation | Maintainability. Documentation generation tools and standards will be investigated. |

---

<div style="page-break-after: always;"></div>

# 3. Subject Integration

## 3.1 Object-Oriented Programming

**Language Version and Development Kit:** [**Java 21 LTS**](https://www.oracle.com/java/technologies/downloads/#jdk21-windows)  
**Framework:** [**libGDX 1.14.2**](https://github.com/libgdx/libgdx/releases/tag/1.14.2)  
**IDE:** [**IntelliJ IDEA**](https://www.jetbrains.com/idea/download/)

The following concepts will be put into practice:

- Classes.
- Objects.
- Encapsulation.
- Inheritance.
- Polymorphism.
- Interfaces.

The game logic will manage character behavior, events for each level, and the consequences of the player's decisions.

> The detailed UML diagram will be developed during the project's design phase.

<div style="page-break-after: always;"></div>

## 3.2 Databases

**Engine:** SQLite (local, `.db` file)  
**Connection:** JDBC with URL `jdbc:sqlite:game_data.db`

The SQLite database will run locally alongside the video game, without requiring installation of a separate server.

### 3.2.1 Main tables and fields

| Table | Fields | Description |
| :--- | :--- | :--- |
| **Player** | `id` (PK), `name`, `current_level`, `total_points`, `total_time_seconds`, `last_connection`, `games_completed` | Player profile. Loaded when logging in or creating a game. Saved when exiting or completing a level. |
| **Missions** | `id` (PK), `player_id` (FK), `level` (1-5), `completed` (0/1), `score`, `attempts`, `stars` (0-3), `time_seconds`, `completion_date` | Status of each level per player. Loaded when starting each level. Saved upon completion or failure. |
| **Inventory** | `id` (PK), `player_id` (FK), `tool_name`, `unlocked` (0/1), `remaining_uses` (NULL if unlimited) | Player's tools. Loaded when starting a game. Saved after unlocking or using a tool. |
| **Achievements** | `id` (PK), `player_id` (FK), `achievement_id` (1-20), `unlocked` (0/1), `unlock_date` | Achievements obtained. Loaded when logging in. Saved when unlocking a new achievement. |
| **Statistics** | `id` (PK), `player_id` (FK), `total_attempts`, `total_successes`, `levels_completed`, `average_time`, `total_findings`, `total_errors` | Overall performance. Loaded when logging in. Updated upon completing each level. |
| **Configuration** | `id` (PK), `player_id` (FK), `volume` (0-100), `subtitles` (0/1), `notifications` (0/1), `difficulty` ('easy'/'normal'/'hard') | Player preferences. Loaded when logging in. Saved when changing any option. |
| **History** | `id` (PK), `player_id` (FK), `event`, `detail`, `date_time`, `related_level` (NULL if global) | Log of relevant events. Loaded only to display history. Saved when each event occurs. |
| **Concepts** | `id` (PK), `player_id` (FK), `concept_id`, `discovered` (0/1), `discovery_level`, `discovery_date` | Personal educational glossary. Loaded when logging in. Saved when discovering a new concept. |

<div style="page-break-after: always;"></div>

### 3.2.2 CRUD Operations

- **Initialization:** When the game starts, if the database does not exist, all tables are created with their schemas.
- **Loading:** When selecting "Continue", the player's data and progress are loaded. When starting a level, the state of that specific level is loaded.
- **Automatic saving:** Every 5 minutes (time-based), upon completing a level, and when changing levels.
- **Manual saving:** When the player selects "Save" from the pause menu.
- **Update:** When using tools (Inventory updated), when completing objectives (Missions updated), when unlocking achievements (Achievements updated), and when changing configuration.
- **Deletion:** Only complete game deletion is allowed (cascading delete by `player_id`) from the main menu.

### 3.2.3 Relationships

| Source Table | Relationship | Target Table | Description |
| :--- | :--- | :--- | :--- |
| Player | 1 → M | Missions | A player has mission records for each level. |
| Player | 1 → M | Inventory | A player can possess multiple tools. |
| Player | 1 → M | Achievements | A player can unlock multiple achievements. |
| Player | 1 → 1 | Statistics | A player has a single statistics record. |
| Player | 1 → 1 | Configuration | A player has a single configuration. |
| Player | 1 → M | History | A player can have multiple logged events. |
| Player | 1 → M | Concepts | A player has a personal glossary of concepts. |

**Referential integrity:** All foreign keys (`player_id`) reference the `Player(id)` table. When a player is deleted, all their associated records are cascaded.

### 3.2.4 Loading and saving moments

| Moment | Action | Data involved |
| :--- | :--- | :--- |
| Game start | Load | General configuration |
| Profile selection | Load | Player, Statistics, Achievements, Inventory, Configuration |
| Level start | Load | Missions (for that level), Concepts |
| Tool usage | Save | Inventory (remaining_uses) |
| Concept discovery | Save | Concepts (discovered=1) |
| Configuration change | Save | Configuration |
| Level completion | Save | Missions, Statistics, Achievements, Player (total_points) |
| Manual save | Save | All data for the active profile |
| Automatic save | Save | All data for the active profile (every 5 minutes) |
| Game end | Save | All data for the active profile |

## 3.3 Computer Project

Planning, organization, and documentation of the development: definition of objectives and scope, identification of functional and non-functional requirements, stage planning, technical documentation, version management with Git, and product/QA (Quality Assurance) validation.

## 3.4 Systems Analysis

Identification of actors and use cases, requirements analysis, modeling of overall operation, modular component design, definition of interactions, and evaluation of implementation alternatives. A user manual with instructions and a glossary will be written.

---

<div style="page-break-after: always;"></div>

# 4. Video Game Description

## 4.1 Gameplay Progression

A game begins with the selection of a mission from the level map. Then the player receives a briefing explaining the objective and context of the mission.

The player must explore the scenario in top-down view, observe the environment, and identify key elements (vehicles, NPCs, access points, objects). They gather information using the mobile device (scanning, photographs) and use the available tools according to the level (SDR, terminal, RFID cloner, etc.).

They must solve the level's main challenge by executing the simulated attack at the right moment. Finally, they must escape the scenario without being detected.

Upon completing the level, they receive an evaluation with score, statistics, learned concepts, and, fundamentally, **how to prevent and mitigate that attack in real systems**.

## 4.2 General Mechanics

**Recurring mechanics:** Movement and exploration in top-down view, observation and reconnaissance, interaction with objects and NPCs, tool usage, execution of simulated attacks, educational feedback.

### 4.2.1 Tool system (Minecraft-style hotbar)

| Tool | Levels | Usage |
| :--- | :--- | :--- |
| Mobile device | All | Mission, hints, scanner, camera |
| SDR | 1 | Jamming/Replay |
| Simulated terminal | 2, 3, 5 | Predefined commands |
| Sniffer | 3 | Packet capture and filtering |
| RFID Cloner | 4, 5 | Card copying |
| Lockpick | 4, 5 | Lock opening |
| Pwn Plug | 4 | Device planting |
| USB Rubber Ducky | 5 | Data extraction |

<div style="page-break-after: always;"></div>

### 4.2.2 Hint system
3 progressive levels (general → tool → step-by-step solution) with slight score penalty.

### 4.2.3 Victory and defeat
**Victory:**

Each mission has primary and secondary objectives.

The mission will end successfully when the primary objective is completed (executing the simulated attack and obtaining the proof of concept).

Secondary objectives will award higher scores.

**Defeat:**

The player can fail if they:

- Are discovered.
- Lose the objective.
- Exhaust critical opportunities.
- Trigger security measures.

### 4.2.4 Exploration

Scenarios can be freely explored in top-down view.

Relevant information will not always be explicitly marked.

The player must observe behaviors and relate clues.

### 4.2.5 Decision Making

Some actions will have consequences.

Choosing one path may facilitate or hinder the rest of the mission.

## 4.3 Dynamics and Difficulty Curve

| Level | Demonstration (simulated attack) | Difficulty |
| :--- | :--- | :--- |
| Parking | RollJam attack on vehicle entry system. | Low |
| Park | WPA/WPA2 handshake capture and brute force. | Low-medium |
| Coffee Store | MITM interception and credential extraction. | Medium |
| Clinic | Physical access control bypass (RFID, lock picking). | Medium-high |
| Datacenter | Data exfiltration from critical infrastructure. | High |

**Estimated total time:** 75-95 minutes.

<div style="page-break-after: always;"></div>

## 4.4 Controls

The character can move freely around the scenario in top-down view using the keyboard and perform interactions using the keyboard and mouse.

| Action | PC |
| :--- | :--- |
| Move | WASD / Arrow keys |
| Look | Mouse |
| Interact | E / Left click |
| Open tools | Tab / Click on icon |
| Execute | Enter / Click |
| Pause | Escape |

**Accessibility:** Subtitles and on-screen reminders.

<div style="page-break-after: always;"></div>

## 4.5 Sketches

Below are conceptual wireframes of the main visual elements:

### 4.5.1 Main Menu
Background with frequency spectrum and network node animation. Terminal-style options:
![main-menu](https://github.com/GonzaStd/noClick/blob/main/.github/images/main-menu.png?raw=true)