<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Parking Spot Availability Tracker" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CENG--1801-Software%20Engineering-0ea5e9?style=for-the-badge" alt="CENG-1801 Software Engineering" />
  <img src="https://img.shields.io/badge/Agile-5%20Iterations-22c55e?style=for-the-badge" alt="Agile: 5 iterations" />
  <img src="https://img.shields.io/badge/BPMN-2.0-eab308?style=for-the-badge" alt="BPMN 2.0" />
  <img src="https://img.shields.io/badge/Lucidchart-Models-f97316?style=for-the-badge" alt="Lucidchart models" />
  <img src="https://img.shields.io/badge/Netlify-Live%20Prototype-00C7B7?style=for-the-badge&logo=netlify&logoColor=white" alt="Netlify live prototype" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Status: completed" />
</p>

<p align="center">
  <a href="https://parking-spot-availability-tracker.netlify.app"><b>Live prototype</b></a> ·
  <a href="Key%20Files/1%20-%20Project%20Report.pdf"><b>Project report</b></a> ·
  <a href="Key%20Files/2%20-%20Presentation.pdf"><b>Presentation</b></a> ·
  <a href="Key%20Files/BPMN%20Models"><b>BPMN models</b></a>
</p>

A campus parking system for Al-Baha University (Al-Aqiq campus) that shows which parking spots are free before students drive there, lets them reserve a spot, and guides them to it with Google Maps.

Course project for **CENG-1801 Software Engineering**, Faculty of Engineering, Al-Baha University, Fall 2026 (Group 2).

## 📊 At a glance

| Agile iterations | Use case model versions | Use case specs | User stories | NFRs | BPMN models | Sample spots | Test cases | Defects fixed |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **5** | **5** | **4** | **6** | **7** | **7** | **168** | **21** | **9** |

<p align="center">
  <img src="Week%2012%20to%2014%20-%20Prototype%2C%20Reports%20and%20Presentation/Report%20Figures/Figure%2014%20-%20Parking%20Map.jpg" width="100%" alt="The prototype's parking map" />
</p>

## 🚀 Start here

The [Key Files](Key%20Files) folder has a copy of every important file, numbered in reading order:

| # | File | What it is |
|---|---|---|
| 1 | [Project Report (PDF)](Key%20Files/1%20-%20Project%20Report.pdf) · [Word](Key%20Files/1%20-%20Project%20Report.docx) | The full project report |
| 2 | [Presentation (PDF)](Key%20Files/2%20-%20Presentation.pdf) · [PowerPoint](Key%20Files/2%20-%20Presentation.pptx) | The final presentation (the PowerPoint has speaker notes) |
| 3 | [Prototype (HTML)](Key%20Files/3%20-%20Prototype.html) | The working prototype in one file; download it and open it in a browser |
| 4 | [System Scenario V4](Key%20Files/4%20-%20System%20Scenario%20V4.pdf) | The final scenario, in Arabic (the English version is in section 3 of the report) |
| 5 | [Use Case Model V5 (PDF)](Key%20Files/5%20-%20Use%20Case%20Model%20V5.pdf) · [PNG](Key%20Files/5%20-%20Use%20Case%20Model%20V5.png) | The final use case model |
| 6 | [Non-Functional Requirements](Key%20Files/6%20-%20Non-Functional%20Requirements.txt) | The 7 quality requirements with justifications |
| 7 | [BPMN Models](Key%20Files/BPMN%20Models) | All 7 BPMN 2.0 process models |

The week folders keep the full history of how each piece was made.

## 🎯 The problem

Parking on campus is limited and managed without any system. Students cannot see which spots are free before arriving, so they circle the lots and arrive late. Some park in unauthorized areas and get fined, accessible spots are taken by drivers without a permit, and security has no way to check who may park where, or for how long.

## 💡 The solution

Every spot on a live, color-coded map shows when it will be free:

| Color | Meaning |
|---|---|
| 🟩 Green | Free now |
| 🟨 Yellow | Free in 1–5 minutes |
| 🟧 Orange | Free in 5 minutes – 1 hour |
| 🟥 Red | Reserved for more than 1 hour |

A student picks a building (the system assigns the nearest free spot) or picks a specific spot on the map, reserves it, checks in on arrival, and opens Google Maps for directions to the exact spot.

### Business rules

| Rule | Detail |
|---|---|
| One at a time | One reservation per student at a time |
| Check-in window | Check in within 15 minutes or the spot is released |
| Duration | Maximum 3 hours, extendable by 30 minutes up to two times |
| Accessible spots | For eligible students only |

**Actors:** Student · Student with disability · Security officer · System administrator

## 🔁 How we built it

We worked in five Agile iterations, from the scenario to the prototype. Each iteration delivered an increment, got feedback, and improved what came before it.

```
Scenario ──► Use cases ──► Requirements ──► BPMN ──► Prototype
 Week 4      Weeks 4–6     Weeks 6–8      Weeks 10–11  Weeks 12–14
```

| Iteration | Weeks | Increment |
|---|---|---|
| 1. Scenario | 4 | Final system scenario, after 4 versions (the first draft was handwritten in Arabic) |
| 2. Use cases | 4–6 | Use case model in 5 iterations, 4 full use case specifications, 6 user stories |
| 3. Requirements | 6–8 | 7 non-functional requirements, each with a justification |
| 4. BPMN | 10–11 | 7 BPMN 2.0 process models |
| 5. Prototype | 12–14 | A working, tested web prototype, the final report and the presentation |

Feedback changed earlier work: the instructor's feedback in Week 7 changed the include and extend relationships in the use case model, and testing the prototype added a new requirement (book a busy spot from the moment it becomes free, the "When free" start time).

### Use case model, final version (V5)

<p align="center">
  <img src="Key%20Files/5%20-%20Use%20Case%20Model%20V5.png" width="100%" alt="Final use case model" />
</p>

<details>
<summary><b>How the use case model evolved (V1 → V5)</b></summary>
<br>

| Version | Figure |
|---|---|
| Initial | <img src="Week%2012%20to%2014%20-%20Prototype%2C%20Reports%20and%20Presentation/Report%20Figures/Figure%202%20-%20Initial%20Use%20Case%20Model.jpg" width="600" alt="Initial use case model" /> |
| V2 | <img src="Week%2012%20to%2014%20-%20Prototype%2C%20Reports%20and%20Presentation/Report%20Figures/Figure%203%20-%20Use%20Case%20Model%20V2.png" width="600" alt="Use case model V2" /> |
| V3 | <img src="Week%2012%20to%2014%20-%20Prototype%2C%20Reports%20and%20Presentation/Report%20Figures/Figure%204%20-%20Use%20Case%20Model%20V3.png" width="600" alt="Use case model V3" /> |
| V5 (final) | <img src="Week%2012%20to%2014%20-%20Prototype%2C%20Reports%20and%20Presentation/Report%20Figures/Figure%205%20-%20Final%20Use%20Case%20Model%20V5.png" width="600" alt="Final use case model V5" /> |

</details>

### Key business processes (BPMN 2.0)

**Reserve a New Spot:** two ways in (a specific spot, or a building where the system assigns one), one confirmation.

<p align="center">
  <img src="Key%20Files/BPMN%20Models/1%20-%20Reserve%20a%20New%20Spot.png" width="100%" alt="BPMN - Reserve a New Spot" />
</p>

**Issue a Violation:** the security officer verifies the car against its reservation and issues one or more violation types (overstay, reserved spot misuse, accessible spot misuse).

<p align="center">
  <img src="Key%20Files/BPMN%20Models/3%20-%20Issue%20a%20Violation.png" width="100%" alt="BPMN - Issue a Violation" />
</p>

<details>
<summary><b>The other five BPMN models</b></summary>
<br>

**Reserve a Spot for a Student with Disability**

<img src="Key%20Files/BPMN%20Models/2%20-%20Reserve%20a%20Spot%20for%20a%20Student%20with%20Disability.png" width="100%" alt="BPMN - Reserve a Spot for a Student with Disability" />

**Check In**

<img src="Key%20Files/BPMN%20Models/4%20-%20Check%20In.png" width="100%" alt="BPMN - Check In" />

**Check Out**

<img src="Key%20Files/BPMN%20Models/5%20-%20Check%20Out.png" width="100%" alt="BPMN - Check Out" />

**Extend a Reservation**

<img src="Key%20Files/BPMN%20Models/6%20-%20Extend%20a%20Reservation.png" width="100%" alt="BPMN - Extend a Reservation" />

**Cancel a Reservation**

<img src="Key%20Files/BPMN%20Models/7%20-%20Cancel%20a%20Reservation.png" width="100%" alt="BPMN - Cancel a Reservation" />

</details>

## 📋 Requirements

**Core use cases (full specifications):** View Available Parking Spots · Reserve a New Spot · Issue a Violation · Reserve Accessible Spot

**User stories:** Cancel a Reservation · Check Out of a Spot · Update Spot Status Manually · Redirect to Google Maps · Check In to a Spot · Manage Parking Spots

**Non-functional requirements:**

| ID | Requirement | Target |
|---|---|---|
| NFR-1 | Response time | Map and reservation confirmation within 2 seconds |
| NFR-2 | Real-time updates | Spot changes reach all users within 5 seconds |
| NFR-3 | Reliability | No spot reserved twice at the same moment; 15-minute grace period applied exactly |
| NFR-4 | Availability | 99% of university working hours |
| NFR-5 | Usability | Log in and find a free spot within 1 minute |
| NFR-6 | Reusability | Navigation through Google Maps instead of a custom service |
| NFR-7 | Security | Role-based access; disability status visible to authorized users only |

## 🖥️ The prototype

- **Type:** throwaway, high fidelity, vertical (one web page with the real booking rules inside)
- **Map:** traced from satellite imagery of the real campus, buildings B2 to B5 with 168 sample spots, each with real GPS coordinates
- **Screens:** student map and reservation, accessible spot rules, security officer verification and violations, administrator accounts and eligibility
- **Data:** sample data only, stored in the browser (`localStorage`); all names and IDs in the prototype are fictional
- **Built with:** Claude (AI assistant), hosted on Netlify

**Run it:** open the [live site](https://parking-spot-availability-tracker.netlify.app), or download [3 - Prototype.html](Key%20Files/3%20-%20Prototype.html) and open it in any modern browser. Sign in with one of the sample accounts shown on the login screen. Open the app in two tabs to watch a reservation update in real time.

<details>
<summary><b>Screenshots</b></summary>
<br>

| Reserve a specific spot ("When free") | Accessible spot rejected |
|:---:|:---:|
| <img src="Week%2012%20to%2014%20-%20Prototype%2C%20Reports%20and%20Presentation/Report%20Figures/Updated/Figure%2016%20-%20Reserve%20Specific%20Spot.jpg" alt="Reserve a specific spot" /> | <img src="Week%2012%20to%2014%20-%20Prototype%2C%20Reports%20and%20Presentation/Report%20Figures/Updated/Figure%2017%20-%20Accessible%20Spot%20Rejected.jpg" alt="Accessible spot rejected" /> |
| **My reservation** | **Security officer: issue a violation** |
| <img src="Week%2012%20to%2014%20-%20Prototype%2C%20Reports%20and%20Presentation/Report%20Figures/Updated/Figure%2018%20-%20My%20Reservation.jpg" alt="My reservation" /> | <img src="Week%2012%20to%2014%20-%20Prototype%2C%20Reports%20and%20Presentation/Report%20Figures/Updated/Figure%2019%20-%20Issue%20Violation.jpg" alt="Issue a violation" /> |
| **Phone view** | **Google Maps directions** |
| <img src="Week%2012%20to%2014%20-%20Prototype%2C%20Reports%20and%20Presentation/Report%20Figures/Updated/Figure%2021%20-%20Phone%20View.jpg" alt="Phone view" /> | <img src="Week%2012%20to%2014%20-%20Prototype%2C%20Reports%20and%20Presentation/Report%20Figures/Updated/Figure%2022%20-%20Google%20Maps%20Directions.jpg" alt="Google Maps directions" /> |

</details>

## 🧪 Testing

| Test cases | Defects found and fixed | Concurrent booking runs | Screen widths |
|:---:|:---:|:---:|:---:|
| **21** | **9** | **60**, no lost or duplicated booking | **320 – 1920 px** |

Testing covered boundary values (durations, check-in and check-out times, extensions), accessible spot eligibility for every spot and account combination, accessibility (WCAG 2.1 AA) and screen widths from 320 to 1920 px. Two students booking the same spot at the same moment was tested 60 times with no lost or duplicated booking.

## 📁 Repository structure

```
Key Files                                   Copies of the most important files (start here)
Week 4 - Scenario, Actors, Use Cases        Initial scenario (V1, V2), functionality and actors, first use case model
Week 5 - Initial Use Case Model             Use case model V2 (hand drawn)
Week 6 - Use Case Specs and Stories         Scenario V4, use case models V3 to V5, core use case specifications
Week 8 - NFRs and BPMN Selection            Non-functional requirements
Week 10 and 11 - BPMN                       7 BPMN 2.0 models, use case tables
Week 12 to 14 - Prototype, Reports and Presentation
    Prototype/                              Prototype HTML (also the Netlify deploy folders)
    Report Figures/                         Screenshots and diagrams used in the report
    SE Project Report ... .pdf / .docx      Final report
    Parking Spot Tracker - Presentation     Final presentation (PDF and PowerPoint)
    campus_locations.json, parking_spots.csv  Spot coordinates used by the prototype
assets                                      README banner
```

Each week folder has a `Tasks.txt` with the course task for that week.

> [!NOTE]
> Some early files are the original Arabic drafts: the initial scenario (V1, V2) and the functionality and actors list in Week 4, and the handwritten System Scenario V4. The English version of the final scenario is in section 3 of the report.

## 🛠️ Tools

Lucidchart (use case and BPMN models) · Claude (prototype, testing support) · Netlify (hosting) · Google Maps (satellite imagery and coordinates)

## 📚 References

1. Lethbridge, T. C., & Laganière, R. (2005). *Object-Oriented Software Engineering: Practical Software Development Using UML and Java* (2nd ed.). McGraw-Hill.
2. CENG-1801 Software Engineering lecture slides, Al-Baha University: Modeling Business Processes with BPMN 2.0; BPMN Practice Workshop; AI Prototyping for Requirements Elicitation; Agile software development.

---

<p align="center"><sub>Course project · CENG-1801 Software Engineering · Al-Baha University · Fall 2026</sub></p>
