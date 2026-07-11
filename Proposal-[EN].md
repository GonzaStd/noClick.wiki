# 1. Introduction

Cybersecurity is often taught through documentation, isolated labs, or technical challenge platforms. Although these approaches allow learning tools and concepts, they often overlook the context in which attacks actually occur and how different disciplines interact.

**noClick** proposes a different approach: learning cybersecurity through a video game where the player must analyze situations, make decisions, and apply real concepts within scenarios inspired by security audits, penetration testing, and social engineering.

The project seeks to combine entertainment and learning, allowing the player to experience technical concepts using tools and procedures similar to those employed in real environments, but adapted to a progressive experience.

## 1.1 General Objective

Develop a 2D educational video game for PC that allows learning real cybersecurity concepts through interactive challenges.

The project aims to:

- Encourage critical thinking.
- Teach real technical concepts.
- Relate physical and logical security.
- Present professionally used tools.
- Promote good practices.
- Maintain a balance between entertainment and learning.

## 1.2 General Idea

**noClick** is an educational cybersecurity video game where the player assumes the role of an ethical hacker who must overcome different missions inspired by real penetration testing scenarios. Each level presents a different problem where the player must observe the environment, identify vulnerabilities, and decide the best strategy.

The game does not intend to teach only commands or tools, but to develop a way of thinking based on analysis, observation, and problem-solving.

## 1.3 Game Philosophy

The name **noClick** represents the project's central philosophy: the most sophisticated attacks do not always depend on the victim clicking on a link. In many cases, it is enough to take advantage of trust, a conversation, a misconfiguration, or an already existing vulnerability. The player understands that cybersecurity is not only about computer tools, but also about understanding human behavior.

## 1.4 Project Identity

**Name and slogan:** *noClick: Zero clicks. Full access.*

**Logo:** A crossed-out mouse cursor that conveys: not clicking (as it is one of the easiest ways to get infected), not needing the victim to click (more sophisticated attack), and the modern *Zero-Click* concept.

![noClick-logo](./noClick-logo-small.jpeg)
![noClick logo inverted](./noClick-logo-inverted-small.jpeg)

It simultaneously represents:

- Not clicking.
- Not needing the victim to click.
- Solving problems through intelligence rather than force.
- The modern concept of *Zero-Click* attacks.

---

# 2. Scope

## 2.1 Minimum Scope (Minimum Viable Product, MVP)

The MVP includes a single complete level that validates the concept's viability, the integration between entertainment and learning, the use of real cybersecurity concepts, and the potential for expansion.

**MVP Completion Criteria:** It will be considered finished when the player can:
- Start a game from the main menu.
- Complete the Parking level (identify vehicle, execute attack, obtain folder, escape).
- Manually save the game.
- Load a saved game.
- Finish with victory or defeat according to the level's conditions.
- View a results screen with score and learned concepts.

### 2.1.1 Level 1: Parking

**Objective:** Access information inside a car using an SDR (*Software Defined Radio*) device. The player walks through the parking lot, identifies the target vehicle, waits for the owner to approach, and executes a Jamming or Replay attack at the right moment. Once inside, they search for and photograph a folder with company information.

**Concepts it teaches:** Radio frequencies (313/315/433 MHz), Rolling Code, Jamming vs Replay, physical access in cybersecurity.

**Main mechanics:**
- Identification of the target vehicle by license plate.
- Observation of the NPC's routine (locking, 2-minute wait, unlocking).
- Selection between Jamming (signal inhibition) or Replay (capture and replay).
- Execution at the right moment with visual indicator.
- Search for the folder inside the vehicle.
- Escape without being detected.

**Tools:**
- **Mobile device:** Universal across all levels. Allows consulting mission, hints, scanning, and photographing.
- **SDR device:** Allows adjusting frequency (313/315/433 MHz), selecting attack (Jamming/Replay), and viewing a simplified spectrum.

**Interface and experience:** Third-person view of the parking lot. Mobile device with simulated touchscreen. SDR with simplified technical interface. Visual and textual feedback. Automatic checkpoints.

**Victory/defeat conditions:** Victory by obtaining the folder and escaping. Defeat if the wrong frequency is chosen, timing is missed, or an alarm is triggered.

---

## 2.2 Desirable Scope

Expansion with **four additional levels** that progressively introduce more complex concepts:

### 2.2.1 Level 2: Park
Access to home WiFi network through WPA/WPA2 handshake capture, deauthentication attack, custom dictionary generation with OSINT clues, and brute force attack.

### 2.2.2 Level 3: Coffee Store
Interception of communications on a public network through sniffing, MITM attack, HTTP credential extraction, and Evil Twin phishing.

### 2.2.3 Level 4: Clinic
Physical infiltration into a clinic to plant a device in the server room. Combines RFID, lock picking, tailgating, and pretexting with stealth and guard evasion.

### 2.2.4 Level 5: Datacenter
Infiltration into a high-security datacenter with tiered access zones (Yellow/Orange/Red). Requires credential cloning, biometrics, and data extraction with USB Rubber Ducky.

---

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

The game logic will manage character behavior, the events of each level, and the consequences of the player's decisions.

> The detailed UML diagram will be elaborated during the project's design stage.

## 3.2 Databases

**Engine:** SQLite (local, `.db` file)  
**Connection:** JDBC with URL `jdbc:sqlite:game_data.db`

The SQLite database will run locally alongside the video game, without requiring installation of an independent server.

### 3.2.1 Main Tables

| Table | Description |
| :--- | :--- |
| Player | Profile, level, experience, time |
| Missions | Status, score, attempts |
| Inventory | Unlocked tools and uses |
| Achievements | Unlock and dates |
| Statistics | Overall performance |
| Configuration | Player preferences |
| History | Event log |
| Concepts | Educational glossary |

### 3.2.2 CRUD Operations

Initialization, data loading, autosave (every 5 minutes or upon level completion), manual save, inventory and statistics update.

### 3.2.3 Relationships

| Source table | Relationship | Destination table | Description |
| :--- | :--- | :--- | :--- |
| Player | 1 → M | Missions | A player has mission records for each level. |
| Player | 1 → M | Inventory | A player can own multiple tools. |
| Player | 1 → M | Achievements | A player can unlock multiple achievements. |
| Player | 1 → 1 | Statistics | A player has a single statistics record. |
| Player | 1 → 1 | Configuration | A player has a single configuration. |
| Player | 1 → M | History | A player can have multiple logged events. |
| Player | 1 → M | Concepts | A player has a personal glossary of concepts. |

**Referential integrity:** All foreign keys (`player_id`) reference the `Player(id)` table. When a player is deleted, all their associated records are cascade-deleted.

## 3.3 Computer Project

Planning, organization, and documentation of development: definition of objectives and scope, identification of functional and non-functional requirements, stage planning, technical documentation, version management with Git, and product validation/QA (Quality Assurance).

## 3.4 Systems Analysis

Identification of actors and use cases, requirements analysis, overall functioning modeling, modular component design, interaction definition, and evaluation of implementation alternatives. A user manual with instructions and a glossary will be written.

---

# 4. Video Game Description

## 4.1 Gameplay Progression

A game begins with selecting a mission from the level map. The player then receives a briefing explaining the objective and context of the mission.

The player must explore the scenario, observe the environment, and identify key elements (vehicles, NPCs, access points, objects). They gather information using the mobile device (scanning, photographs) and use the tools available according to the level (SDR, terminal, RFID cloner, etc.).

They must solve the level's main challenge by executing the correct actions at the right time. Finally, they must escape the scenario without being detected.

Upon completing the level, they receive an evaluation with a score, statistics, and learned concepts.

## 4.2 General Mechanics

**Recurring mechanics:** Movement and exploration, observation and recognition, interaction with objects and NPCs, tool usage, attack execution, educational feedback.

### 4.2.1 Tool System (Minecraft-style hotbar)

| Tool | Levels | Use |
| :--- | :--- | :--- |
| Mobile device | All | Mission, hints, scanner, camera |
| SDR | 1 | Jamming/Replay |
| Simulated terminal | 2, 3, 5 | Predefined commands |
| Sniffer | 3 | Packet capture and filtering |
| RFID Cloner | 4, 5 | Card copying |
| Lockpick | 4, 5 | Lock opening |
| Pwn Plug | 4 | Device planting |
| USB Rubber Ducky | 5 | Data extraction |

### 4.2.2 Hint System
3 progressive levels (general → tool → step-by-step solution) with a slight score penalty.

### Victory and Defeat
**Victory:**

Each mission has main and secondary objectives.

The mission will end successfully when the main objective is completed.

Secondary objectives will award a higher score.

**Defeat:**

The player can fail if:

- They are discovered.
- They lose the objective.
- They exhaust critical opportunities.
- They trigger security measures.

### 4.2.3 Exploration

Scenarios can be freely explored.

Relevant information will not always be explicitly marked.

The player must observe behaviors and relate clues.

### 4.2.4 Decision Making

Some actions will have consequences.

Choosing one path may make the rest of the mission easier or harder.

## 4.3 Dynamics and Difficulty Curve

| Level | Main dynamic | Difficulty |
| :--- | :--- | :--- |
| Parking | Stealth and timing | Low |
| Park | Problem-solving | Low-Medium |
| Coffee Store | Analysis and filtering | Medium |
| Clinic | Infiltration and stealth | Medium-High |
| Datacenter | Advanced infiltration | High |

**Estimated total time:** 75-95 minutes.

## 4.4 Controls

The character will be able to move freely around the scenario using the keyboard and will perform interactions using the keyboard and mouse.

| Action | PC |
| :--- | :--- |
| Move | WASD / Arrow keys |
| Look | Mouse |
| Interact | E / Left click |
| Open tools | Tab / Click on icon |
| Execute | Enter / Click |
| Pause | Escape |

**Accessibility:** Subtitles and on-screen reminders.

## 4.5 Wireframes

Conceptual wireframes of the main visual elements are presented below:

### 4.5.1 Main Menu
Background with frequency spectrum and network nodes animation. Options in terminal format:
```
> NEW GAME
> CONTINUE
> OPTIONS
> GLOSSARY
> CREDITS
> EXIT
```

### 4.5.2 Level Map
Aerial view of a city with thematic buildings representing each level. Completed levels appear in green, available in blue, and locked in gray. Connections between levels indicate progression.

![mapa](./mapa-niveles.png)

### 4.5.3 HUD (In-game interface)
- **Top left:** Mission objective (text)
- **Bottom center:** Toolbar (slots: mobile device + level tools)
- **Top right:** Minimap with NPCs and points of interest
- **Bottom right:** Stealth indicator (green/yellow/red) and status
- **Center:** Feedback (success/failure pop-ups)

### 4.5.4 Parking Level
Third-person view of the parking lot with vehicles, NPCs, pillars, and shadow zones. The player appears as a character with a backpack and a device.

### 4.5.5 Mobile Device
Simulated touchscreen. Sections:
- Mission (objectives with checkboxes)
- Hints (3 levels)
- Scanner (credentials, barcodes, license plates)
- Camera (viewfinder with capture button)

### 4.5.6 SDR Device
Simplified technical interface:
- Frequency selector (313/315/433 MHz)
- Frequency spectrum (line graph)
- Mode selector (Jamming/Replay)
- Execute button
- Event log

### 4.5.7 Results Screen
- Score (0-1000)
- Stars (1-3)
- Statistics (time)
- Learned concepts (list)
- Unlocked achievements (if any)
- Buttons: "Next level" and "Retry"

---

# 5. Planning

## 5.1 Work Tactics

As this is an individual project, all research, design, programming, documentation, and testing tasks will be carried out by a single member, organized using Git, GitHub, and Notion.

**Management criteria:**
- Strict prioritization: "First what works, then what looks good"
- Iterative development: each stage produces a functional deliverable
- Continuous documentation: written in parallel with development
- Regular testing: each functionality is tested immediately
- Weekly sprints with concrete objectives

## 5.2 Roadmap

| Stage | Objective | Duration |
| :--- | :--- | :--- |
| Research | Define technologies and architecture | 1 week |
| Base | Configure Java/libGDX project, Git | 1 week |
| MVP - Core | Menu, map, movement, Level 1 | 3 weeks |
| MVP - Tools | SDR, Jamming/Replay, mobile device | 2 weeks |
| MVP - Polish | Sound, hints, basic saving (SQLite) | 2 weeks |
| Validation | Testing and feedback | 1 week |
| Expansion | Levels 2, 3, 4 and 5 | 6 weeks |
| Persistence | Full SQLite | 1 week |
| Final polish | Art, sound, achievements, documentation | 2 weeks |

**Total estimated duration:** 19 weeks (approximately 5 months).

## 5.3 Research Topics

The following technical topics will be researched during development:

| Topic | Reason |
| :--- | :--- |
| LibGDX | Main engine (framework) of the game |
| Scene2D | User interface |
| SQLite | Persistent database |
| JDBC | Java-SQLite connection |
| AI for assets | Graphics generation |
| Pixel art | Visual style |
| Dialogue systems | Narrative and interaction |
| Level design | Game experience |
| Git | Version control |
| Sound and music | Immersion |
| Dependency management | Reproducibility |
| CI/CD | Automation |
| Technical documentation | Maintainability |

## 5.4 Version Control

**Git + GitHub** with simplified Git Flow:
- `main`: stable versions
- `develop`: continuous integration
- `feature/*`: new functionalities
- `hotfix/*`: urgent fixes

**Conventional Commits:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.

**Repository structure:**
```
/noClick
├── .gitignore
├── README.md
├── LICENSE
├── build.gradle
├── /src
│   ├── /main
│   │   ├── /java
│   │   └── /resources
│   └── /test
├── /docs
└── /assets
```

## 5.5 Management with Notion

**Structure:** Dashboard, Roadmap, Current Sprint, Backlog, Technical documentation, Design, Research notes, Testing.

**Task states:** Backlog → Prioritized → In progress → In review → Completed → Blocked.

---

# 6. Inspiration

The development of **noClick** finds its main source of inspiration in the **Darknet Diaries** podcast (Jack Rhysider), which becomes the narrative, technical, and pedagogical backbone of the game. Its philosophy — "real hacker stories are more impactful and educational than any manual" — translates into each level recreating an authentic scenario documented in episodes, the player understanding the human context and the technical "why", and the tools being explained in their real context.

**Episode → level mapping:**

| Level | Key episodes |
| :--- | :--- |
| Parking | #82 "RollJam", #113 "The Jeep Hack" |
| Park | #10 "Xbox Underground", #116 "The Pizza Problem" |
| Coffee Store | #28 "Beirut Bank Job", #64 "The Spy" |
| Clinic | #75 "Black Duck Eggs", #89 "Just Visiting" |
| Datacenter | #135 "Stuxnet", #89 "Just Visiting" |

**Other influences:**

| Source | Influence |
| :--- | :--- |
| Mr. Robot | Hacker aesthetic, tense atmosphere |
| Watch Dogs | Mobile device as a tool |
| GreyHack | Simulated terminal and realism |
| Hacknet | Narrative and progression |

---

# 7. Contributions

## 7.1 Technical Realism

One of the main contributions of the project is the use of real cybersecurity concepts adapted to an educational experience. Although the game simplifies certain procedures to maintain gameplay, it represents authentic tools and techniques:

| Tool/Technique | Use in the game |
| :--- | :--- |
| GNU/Linux Terminal (bash/sh) | Execution of simulated commands |
| Wi-Fi Networks | Handshake capture, deauthentication |
| SDR (Radio Frequency) | Jamming and Replay in Parking |
| Sniffing and ARP Spoofing | Interception in Coffee Store |
| RFID and cloning | Physical access in Clinic and Datacenter |
| Lock picking | Bypassing locks |
| OSINT | Gathering clues for dictionaries |
| Rolling Code | Vehicle security systems |
| PLC and Modbus | Industrial control |
| Exfiltration | Data extraction |

In future versions, a real GNU/Linux distribution could be used running inside the game to increase the level of immersion.

---

# 8. Conclusion

**noClick** proposes an innovative approach to learning cybersecurity through a video game that combines entertainment and technical rigor. The project integrates the four subjects of the academic cycle and promotes autonomous research into tools and technologies.

The MVP (Level 1: Parking) validates the concept with simple yet technically precise mechanics. The desirable scope expands the experience with four additional levels covering everything from WiFi attacks to physical infiltrations in high-security environments.

The inspiration from **Darknet Diaries** ensures that each level is anchored in real stories, making learning contextualized and memorable. Detailed stage planning, with tools like Git, GitHub, and Notion, guarantees an orderly and documented development.

The expected result is a functional, entertaining, and rigorous educational video game that allows players to develop a way of thinking based on analysis, observation, and problem-solving in cybersecurity.

---

# 9. Approval

**Signature:** _________________________

**Name:** _________________________

**Date:** _________________________