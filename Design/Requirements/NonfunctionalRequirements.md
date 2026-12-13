<!-- omit in toc -->
# Non-Functional Requirements

- [RFC 8174](#rfc-8174)
- [Progress Tracking Markers](#progress-tracking-markers)
- [Grounding](#grounding)
  - [Definition](#definition)
  - [Best Practices to Document Non-Functional Requirements](#best-practices-to-document-non-functional-requirements)
  - [The Software "-ilities"](#the-software--ilities)
- [0000: Functional Suitability](#0000-functional-suitability)
  - [X ! NJ 0020:  Predefined Engine](#x--nj-0020--predefined-engine)
- [1000: Performance Efficiency](#1000-performance-efficiency)
  - [1100: Time Behaviour](#1100-time-behaviour)
    - [X ! CN 1110: Tournament Execution Speed](#x--cn-1110-tournament-execution-speed)
    - [X ! CN 1120: Sanity-Default ; Match/Turn Execution Speed](#x--cn-1120-sanity-default--matchturn-execution-speed)
    - [S ! NCJ 1130: Match Parallelization/Concurrency](#s--ncj-1130-match-parallelizationconcurrency)
    - [S ! NC 1140: Sanity-Default; Submission Processing Speed](#s--nc-1140-sanity-default-submission-processing-speed)
    - [J ! CNS 1150: Web UI MUST remain responsive during all operations](#j--cns-1150-web-ui-must-remain-responsive-during-all-operations)
    - [C ! ANJ 1160: Sanity-Default ; Turns MUST Take Less Than 200ms Per Bot](#c--anj-1160-sanity-default--turns-must-take-less-than-200ms-per-bot)
    - [1170: Rendering Speed (Visualizer)](#1170-rendering-speed-visualizer)
    - [1180: Immediate Announcements MUST Be Posted Within 100ms From Creation](#1180-immediate-announcements-must-be-posted-within-100ms-from-creation)
    - [S ! NJC 1190: Test Start Speed](#s--njc-1190-test-start-speed)
  - [1200: Resource Utilization](#1200-resource-utilization)
    - [X ! SNJC 1210: Server Memory Utilization](#x--snjc-1210-server-memory-utilization)
    - [A ! NSCJ 1220: Client Memory Utilization](#a--nscj-1220-client-memory-utilization)
    - [X ! NSCJ 1230: Server CPU Utilization](#x--nscj-1230-server-cpu-utilization)
    - [N ! C 1240: Client CPU Utilization](#n--c-1240-client-cpu-utilization)
    - [X ! CS 1250: Server Disk Space Utilization](#x--cs-1250-server-disk-space-utilization)
    - [N ! 1260: Client Disk Space Utilization](#n--1260-client-disk-space-utilization)
    - [X ! NJC 1270: Server Networking Utilization](#x--njc-1270-server-networking-utilization)
    - [N ! 1280: Client Networking Utilization](#n--1280-client-networking-utilization)
  - [1300: Capacity](#1300-capacity)
    - [X ! CNJ 1310: Number of Teams in a Competition](#x--cnj-1310-number-of-teams-in-a-competition)
    - [S ! NCJ 1320: Number of Bots in a Match](#s--ncj-1320-number-of-bots-in-a-match)
    - [C ! SJ 1330: Number of Turns in a Match](#c--sj-1330-number-of-turns-in-a-match)
    - [S ! C 1340: Number of Tournament Runs in a Competition](#s--c-1340-number-of-tournament-runs-in-a-competition)
    - [S ! C 1350: Number of Visualizations in a Competition](#s--c-1350-number-of-visualizations-in-a-competition)
    - [S ! CJ 1360: Number of Matches in a Tournament](#s--cj-1360-number-of-matches-in-a-tournament)
    - [J ! CS 1370: Number of Submissions in a Competition](#j--cs-1370-number-of-submissions-in-a-competition)
    - [J ! CS 1380: Number of Test Matches in a Competition](#j--cs-1380-number-of-test-matches-in-a-competition)
    - [J ! CS 1390: Number of Site Visitors](#j--cs-1390-number-of-site-visitors)
- [2000: Compatibility](#2000-compatibility)
  - [2100: Co-existence](#2100-co-existence)
    - [2110: System Ports](#2110-system-ports)
    - [J ! NCS 2120: Dependencies](#j--ncs-2120-dependencies)
    - [J ! NC 2130: File Storage Locations](#j--nc-2130-file-storage-locations)
  - [2200: Interoperability](#2200-interoperability)
    - [N ! CJ 2210: Engine Implementation](#n--cj-2210-engine-implementation)
    - [J ! NSC 2220: Bot Implementation](#j--nsc-2220-bot-implementation)
    - [2230: Web UI Can Be Used In Modern Browsers](#2230-web-ui-can-be-used-in-modern-browsers)
    - [N ! C 2240: Standardized Data Transmission Protocol Between Services](#n--c-2240-standardized-data-transmission-protocol-between-services)
    - [J ! C 2250: Data Transmission Reliability](#j--c-2250-data-transmission-reliability)
    - [J ! SCN 2260: File Format](#j--scn-2260-file-format)
    - [J ! C 2270: API Spec (Swagger, Postman Collection, etc)](#j--c-2270-api-spec-swagger-postman-collection-etc)
- [3000: Usability](#3000-usability)
  - [3100: Recognizability](#3100-recognizability)
    - [C ! SNJ 3110: Project Repository Visibility](#c--snj-3110-project-repository-visibility)
    - [3120: Project Advertisement](#3120-project-advertisement)
      - [C ! SNJ 3121: Searchability](#c--snj-3121-searchability)
      - [C ! NJ 3122: Engagement](#c--nj-3122-engagement)
    - [J ! SC 3130: User Interface MUST Have Clear Navigation Headings For Core Functionality](#j--sc-3130-user-interface-must-have-clear-navigation-headings-for-core-functionality)
    - [N ! CJ 3140: System MUST Have A Migration Guide For Developers Using Similar Systems](#n--cj-3140-system-must-have-a-migration-guide-for-developers-using-similar-systems)
  - [3200: Learnability](#3200-learnability)
    - [3210: Contribution and Development Guide](#3210-contribution-and-development-guide)
    - [3220: Competition Setup/Development](#3220-competition-setupdevelopment)
    - [3230: Competition Administration](#3230-competition-administration)
    - [C ! NJ 3240: Engine Development](#c--nj-3240-engine-development)
    - [C ! J 3250: System MUST Have A "Getting Started" Guide](#c--j-3250-system-must-have-a-getting-started-guide)
    - [X ! ACJ 3260: Samples \& Examples (a competition that works and could host a tournament, plug and play)](#x--acj-3260-samples--examples-a-competition-that-works-and-could-host-a-tournament-plug-and-play)
    - [X ! ACJ 3270: Common Functionality](#x--acj-3270-common-functionality)
    - [J ! NC 3280: External Tool Usage, Purpose, and Learning Resources](#j--nc-3280-external-tool-usage-purpose-and-learning-resources)
    - [J ! NC 3290: Runbooks For Common Issues](#j--nc-3290-runbooks-for-common-issues)
  - [3300: Operability](#3300-operability)
    - [3310: Competitor Submission](#3310-competitor-submission)
    - [X ! JC 3320: Key Binds](#x--jc-3320-key-binds)
    - [N ! CJ 3330: Client Updates](#n--cj-3330-client-updates)
    - [X ! C 3340: Running Tournaments](#x--c-3340-running-tournaments)
    - [J ! C 3350: Media Controls For Test Submissions](#j--c-3350-media-controls-for-test-submissions)
    - [J ! C 3360: User Visual Feedback](#j--c-3360-user-visual-feedback)
    - [J ! C 3370: Authentication Access In The User Interface](#j--c-3370-authentication-access-in-the-user-interface)
    - [J ! C 3380: External Tools](#j--c-3380-external-tools)
    - [X ! JC 3390: Maximum Clicks to Operation](#x--jc-3390-maximum-clicks-to-operation)
  - [3400: User Error Protection](#3400-user-error-protection)
    - [3410: Administration Safety](#3410-administration-safety)
    - [3420: Input Validation](#3420-input-validation)
      - [X ! JC 3421: User](#x--jc-3421-user)
      - [C ! J 3422: Server](#c--j-3422-server)
    - [C ! J 3430: Destructive Action Prevention](#c--j-3430-destructive-action-prevention)
    - [X ! CJ 3440: Unsaved Changes Warning](#x--cj-3440-unsaved-changes-warning)
    - [X ! CJ 3450: Duplicate Action Prevention](#x--cj-3450-duplicate-action-prevention)
    - [X ! CJ 3460: Safe Defaults](#x--cj-3460-safe-defaults)
    - [X ! CJ 3470: Prevention of Accidental Configuration Changes](#x--cj-3470-prevention-of-accidental-configuration-changes)
    - [X ! CJ 3480: Live Configuration Changes](#x--cj-3480-live-configuration-changes)
    - [X ! JC 3490: Confirmation of Successful Operations](#x--jc-3490-confirmation-of-successful-operations)
  - [3500: UI Aesthetics](#3500-ui-aesthetics)
    - [3510: Theming](#3510-theming)
    - [X ! C 3520: Responsive Layout](#x--c-3520-responsive-layout)
    - [N ! JC 3530: Consistent Visual Style for Important UI Elements](#n--jc-3530-consistent-visual-style-for-important-ui-elements)
    - [N ! CJ 3540: Adherence to System Theme](#n--cj-3540-adherence-to-system-theme)
    - [C ! J 3550: Readability](#c--j-3550-readability)
    - [X ! JC 3560: Empty State Presentation](#x--jc-3560-empty-state-presentation)
    - [X ! JC 3570: Loading State Presentation](#x--jc-3570-loading-state-presentation)
    - [C ! J 3580: UI Tools by User Type](#c--j-3580-ui-tools-by-user-type)
  - [3600: Accessibility](#3600-accessibility)
    - [3610: High Contrast Theme](#3610-high-contrast-theme)
    - [3620: Dark \& Light Modes](#3620-dark--light-modes)
    - [X ! 3630: ScreenReader Compatability](#x--3630-screenreader-compatability)
    - [X ! JC 3640: Color-Independent Information](#x--jc-3640-color-independent-information)
    - [N ! JC 3650: Keyboard/No-Pointer Accessbility](#n--jc-3650-keyboardno-pointer-accessbility)
    - [X ! JC 3660: Visible Focus Indicators](#x--jc-3660-visible-focus-indicators)
- [4000: Reliability](#4000-reliability)
  - [4100: Maturity](#4100-maturity)
    - [J ! NC 4110: Release Model](#j--nc-4110-release-model)
    - [J ! C 4120: SemVer MUST Be Used As The Versioning Standard](#j--c-4120-semver-must-be-used-as-the-versioning-standard)
    - [J ! C 4130: Performance Monitoring](#j--c-4130-performance-monitoring)
      - [J ! C 4131: Performance Phone-Home Option MUST Exist For Users To Opt Into](#j--c-4131-performance-phone-home-option-must-exist-for-users-to-opt-into)
    - [J ! C 4140: User Feedback](#j--c-4140-user-feedback)
      - [J ! C 4141: Sending Crash Logs](#j--c-4141-sending-crash-logs)
    - [J ! C 4150: Forward Compatibility](#j--c-4150-forward-compatibility)
      - [J ! C 4151: Migration Tooling SHOULD Exist For Breaking Changes](#j--c-4151-migration-tooling-should-exist-for-breaking-changes)
  - [4200: Availability](#4200-availability)
    - [4210: System Runtime](#4210-system-runtime)
  - [4300: Fault Tolerance](#4300-fault-tolerance)
    - [4310: Exception Handling](#4310-exception-handling)
    - [4320: Internet Outages](#4320-internet-outages)
      - [4321: Brief Outages](#4321-brief-outages)
      - [4322: Extended Outages](#4322-extended-outages)
    - [J ! C 4330: System Isolation](#j--c-4330-system-isolation)
    - [J ! C 4340: Hardware](#j--c-4340-hardware)
    - [J ! C 4350: Replica Options MUST Be Available](#j--c-4350-replica-options-must-be-available)
  - [4400: Recoverability](#4400-recoverability)
    - [4410: Retry Policies](#4410-retry-policies)
    - [J ! C 4420: Restarting](#j--c-4420-restarting)
      - [J ! C 4421: Restart Isolation Part One](#j--c-4421-restart-isolation-part-one)
      - [J ! C 4422: Restart Isolation Part Two](#j--c-4422-restart-isolation-part-two)
    - [J ! C 4430: Internet Outages](#j--c-4430-internet-outages)
    - [J ! SCA 4440: Match/Round Continuation](#j--sca-4440-matchround-continuation)
    - [J ! SCA 4450: Tournament Continuation](#j--sca-4450-tournament-continuation)
- [5000: Security](#5000-security)
  - [5100: Confidentiality](#5100-confidentiality)
    - [5110: Database Access](#5110-database-access)
    - [S ! CJ 5120: Hash \& Salt Passwords](#s--cj-5120-hash--salt-passwords)
    - [X ! CJ 5130: Inter-Team Confidentiality](#x--cj-5130-inter-team-confidentiality)
      - [S ! C 5131: Submission Source Code](#s--c-5131-submission-source-code)
      - [S ! C 5132: Test Confidentiality (test results, logs, etc.)](#s--c-5132-test-confidentiality-test-results-logs-etc)
    - [S ! CJ 5140: Admin/Host Data (admin dashboard?)](#s--cj-5140-adminhost-data-admin-dashboard)
    - [S ! CJ 5150: Spectator Access](#s--cj-5150-spectator-access)
    - [X ! CJ 5160: API Confidentiality](#x--cj-5160-api-confidentiality)
    - [X ! CJ 5170: Least Access](#x--cj-5170-least-access)
  - [5200: Integrity](#5200-integrity)
    - [X ! J 5210: Containment](#x--j-5210-containment)
    - [C ! SJ 5220: Database Safety](#c--sj-5220-database-safety)
    - [X ! SJC 5230: Submission Integrity](#x--sjc-5230-submission-integrity)
    - [S ! JC 5240: Match \& Round Integrity](#s--jc-5240-match--round-integrity)
  - [5300: Non-repudiation](#5300-non-repudiation)
    - [5310: Logs](#5310-logs)
      - [5311: Central Log Storage](#5311-central-log-storage)
      - [5312: Exceptions](#5312-exceptions)
      - [5313: Context](#5313-context)
      - [5314: Format](#5314-format)
      - [5315: Functions](#5315-functions)
      - [5316: Levels](#5316-levels)
      - [5317: Distribution](#5317-distribution)
    - [5320: Metrics](#5320-metrics)
      - [5321: Central Metrics Storage](#5321-central-metrics-storage)
    - [5330: Traces](#5330-traces)
      - [5331: Central Traces Storage](#5331-central-traces-storage)
    - [5340: Alerts](#5340-alerts)
      - [J ! 5341: Context](#j--5341-context)
      - [J ! C 5342: Exception Notifications](#j--c-5342-exception-notifications)
      - [5343: Security Event Notifications](#5343-security-event-notifications)
  - [5400: Accountability](#5400-accountability)
    - [5410: User Identifier In Logs](#5410-user-identifier-in-logs)
    - [5410: Component Identifier In Logs](#5410-component-identifier-in-logs)
  - [5500: Authenticity](#5500-authenticity)
    - [5510: Login System](#5510-login-system)
      - [X ! 5511: Individual Competitor Login (Discuss w/ Jean \& co.)](#x--5511-individual-competitor-login-discuss-w-jean--co)
      - [X ! 5512: User Authentication](#x--5512-user-authentication)
    - [5520: Identity](#5520-identity)
      - [5521: Identity Server](#5521-identity-server)
      - [N ! SCJ 5522: Identity Verification for User Actions](#n--scj-5522-identity-verification-for-user-actions)
      - [X ! JC 5523: Identity Verification for Calls to Components](#x--jc-5523-identity-verification-for-calls-to-components)
    - [5530: Authorization](#5530-authorization)
      - [S ! CAJ 5531: User Access Scopes](#s--caj-5531-user-access-scopes)
      - [A ! CJ 5532: Component Access Scopes](#a--cj-5532-component-access-scopes)
- [6000: Maintainability](#6000-maintainability)
  - [6100: Testability](#6100-testability)
    - [6110: Test Execution](#6110-test-execution)
    - [6120: Automated Test Execution](#6120-automated-test-execution)
    - [6130: Applying Code Changes](#6130-applying-code-changes)
    - [6140: Local Validation](#6140-local-validation)
    - [6141: Select Local Validation](#6141-select-local-validation)
    - [J ! CS 6150: Components SHOULD be Testable Separately](#j--cs-6150-components-should-be-testable-separately)
    - [J ! CS 6160: A Test Plan Document That Covers Manual Test Cases MUST Exist](#j--cs-6160-a-test-plan-document-that-covers-manual-test-cases-must-exist)
    - [J ! CS 6170: Test Coverage](#j--cs-6170-test-coverage)
    - [J ! CS 6180: Verbosity](#j--cs-6180-verbosity)
  - [6200: Modularity](#6200-modularity)
    - [A ! SJC 6210: Separation of Responsibilities](#a--sjc-6210-separation-of-responsibilities)
    - [A ! SC 6220: Loose Coupling](#a--sc-6220-loose-coupling)
    - [S ! C 6230: Separation of Dependencies](#s--c-6230-separation-of-dependencies)
    - [N ! C 6240: Blackbox](#n--c-6240-blackbox)
    - [X ! CJ 6250: Global Variables](#x--cj-6250-global-variables)
    - [X ! CJ 6260: Data Handling](#x--cj-6260-data-handling)
    - [X ! C 6270: Module Testing](#x--c-6270-module-testing)
  - [6300: Reusability](#6300-reusability)
    - [A ! 6310: Reusable Core Libraries](#a--6310-reusable-core-libraries)
    - [A ! J 6320: Duplicate Logic Prevention](#a--j-6320-duplicate-logic-prevention)
    - [S ! J 6330: UI/UX Reusability/Consistency](#s--j-6330-uiux-reusabilityconsistency)
    - [S ! J 6340: Tournament \& Bracket Logic](#s--j-6340-tournament--bracket-logic)
    - [J ! 6350: Core Template](#j--6350-core-template)
    - [C ! 6360: Game Repo](#c--6360-game-repo)
  - [6400: Analysability](#6400-analysability)
    - [A ! JN 6410: Consistent Code Style](#a--jn-6410-consistent-code-style)
    - [A ! JN 6420: Dependency Visualization](#a--jn-6420-dependency-visualization)
    - [6430: Dependency Documentation](#6430-dependency-documentation)
    - [J ! N 6440: Static Code Analysis](#j--n-6440-static-code-analysis)
  - [6500: Modifiability](#6500-modifiability)
    - [A ! JN 6510: Configuration-Driven Game Rules](#a--jn-6510-configuration-driven-game-rules)
    - [A ! JN 6520: Extensible Game Engine Interfaces](#a--jn-6520-extensible-game-engine-interfaces)
    - [J ! N 6530: Miller's Law-Based Flow Analysis](#j--n-6530-millers-law-based-flow-analysis)
    - [S ! NJ 6540: Configuration](#s--nj-6540-configuration)
- [7000: Portability](#7000-portability)
  - [7100: Adaptability](#7100-adaptability)
    - [7110: Operating Systems](#7110-operating-systems)
    - [7120: Host Machine Migration](#7120-host-machine-migration)
    - [7130: Flexibility](#7130-flexibility)
    - [7140: Max Resource Utilization MUST be Configurable](#7140-max-resource-utilization-must-be-configurable)
    - [7150: Degrees Of Parallelization](#7150-degrees-of-parallelization)
    - [7160: Environment Configuration](#7160-environment-configuration)
    - [7170: Data Export](#7170-data-export)
    - [7180: Timeout Thresholds MUST Be Configurable](#7180-timeout-thresholds-must-be-configurable)
    - [7190: Configurable Data Retention Features](#7190-configurable-data-retention-features)
  - [7200: Installability](#7200-installability)
    - [7210: Installer](#7210-installer)
    - [7220: Uninstaller](#7220-uninstaller)
    - [7230: Skill](#7230-skill)
    - [7240: Local Environment](#7240-local-environment)
    - [7250: Automated Installer/Uninstaller Creation](#7250-automated-installeruninstaller-creation)
    - [7260: Installation Reproducibility](#7260-installation-reproducibility)
    - [7270: Any Manual Installation Dependencies MUST Be Documented And An Installation Guide MUST Exist](#7270-any-manual-installation-dependencies-must-be-documented-and-an-installation-guide-must-exist)
    - [7280: Portable Installation](#7280-portable-installation)
  - [7300: Replaceability](#7300-replaceability)

---

## RFC 8174

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://www.rfc-editor.org/info/bcp14/) [RFC2119](https://datatracker.ietf.org/doc/html/rfc2119) [RFC8174](https://datatracker.ietf.org/doc/html/rfc8174) when, and only when, they appear in all capitals, as shown here.

---

## Progress Tracking Markers

| Symbol                                   | Location               | Meaning                    |
| ---------------------------------------- | ---------------------- | -------------------------- |
| `!`                                      | Start of a requirement | Ready for team review      |
| `%`                                      | Start of a requirement | Implementation in progress |
| `[author initial] ! [reviewer initials]` | Start of a requirement | Review Progress Tracking   |

---

## Grounding

### Definition

Broadly, functional requirements define what a system is supposed to do and non-functional requirements define how a system is supposed to be. Functional requirements are usually in the form of "system shall do requirement", an individual action or part of the system, perhaps explicitly in the sense of a mathematical function, a black box description input, output, process and control functional model or IPO model. In contrast, non-functional requirements are in the form of "system shall be requirement", an overall property of the system as a whole or of a particular aspect and not a specific function. The system's overall properties commonly mark the difference between whether the development project has succeeded or failed.

Non-functional requirements are often called the "quality attributes" of a system. The emergent properties of a system are classified as non-functional requirements. Other terms for non-functional requirements are "qualities", "quality goals", "quality of service requirements", "constraints", "non-behavioral requirements", or "technical requirements". Informally these are sometimes called the "ilities", from attributes like stability and portability. Qualities that is non-functional requirements can be divided into two main categories:

- Execution qualities, such as safety, security and usability, which are observable during operation (at run time).
- Evolution qualities, such as testability, maintainability, extensibility and scalability, which are embodied in the static structure of the system.

As non-functional requirements are all requirements that do not fall into the functional requirements category, they also include both characteristics of the functions and constraints on the system such as non-design items of statutory, regulatory, standards and protocols, or other external requirements.

It is important to specify non-functional requirements in a specific and measurable way.

Excerpt pulled from <https://en.wikipedia.org/wiki/Non-functional_requirement>

### Best Practices to Document Non-Functional Requirements

Here are some best practices that can be followed for documenting non-functional requirements:

- Be Clear: Define non-functional requirements in clear, precise, and quantifiable terms.
- Avoid Ambiguous Terminology: Avoid ambiguity by using clear and consistent terminology while documenting non-functional requirements.
- Align with Business Goals: Ensure that non-functional requirements are aligned with the overall business objectives and user expectations.
- Prioritize Requirements: Prioritize and rank requirements based on what impact they will have on the system.
- Collaborate with Stakeholders: Collaborate with stakeholders including developers, end users, and business analysts, to gather a detailed and comprehensive set of requirements.

Excerpt pulled from <https://www.geeksforgeeks.org/software-engineering/non-functional-requirements-in-software-engineering/#best-practices-to-document-nonfunctional-requirements>

### The Software "-ilities"

Starting at the macro level, these "-ilities" define the abstract concepts that need to be considered when designing any piece of software. I am going to go over the core eight defined in ISO/IEC 25010, for a deeper dive see the links at the end of this section. (9 includes testing methods for each)

1. Functional Suitability
    > Does the software behave as needed? This is focused on the goal of the immediate need. Basically, if the software is meant to say "hello" 12 times, it should say it 12 times. Not 13, not throw an exception, not say "sup" 12 times.
2. Performance Efficiency
    > How performant is the software? Does it have `sleep(500)` after every line? Does it turn the machine it's running on into a heater?
3. Compatibility
    > Can the software be used with other software? Does it have a clear way to work with hardware if needed? Software should be designed so that more software can be made on top of it.
4. Usability
    > Is the software clear and easy to use? Can users learn the software quickly? Is the software protected from user stupidity? Is the software accessible to all?
5. Reliability
    > Is the software able to maintain the appropriate amount of uptime? Can it recover in the event of a fault? Can it retrieve data that may have been lost in the event of a fault?
6. Security
    > Is user information protected correctly? Does the software report all actions that are taken to audit in the event of an issue? Does the software report who or what process took what actions? Does the software appropriately ensure that the identity is verified?
7. Maintainability
    > Is the application testable? Are the components reusable? Are the components able to be changed with minimal impact on others? Is the impact of changes able to be quickly identified and tested without involving the whole? How easy is it to change the software?
8. Portability
    > Is this software able to be replaced with a comparable software relatively easily? Can it work across many different environments? How difficult is it to install or uninstall?

For More Information:

1. <https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=1353217>
2. <http://www.softwarearchitecturenotes.com/architecturerequirements.html>
3. <https://en.wikipedia.org/wiki/List_of_system_quality_attributes>
4. <https://nimblegravity.com/blog/ilities-in-software-engineering>
5. <https://codesqueeze.com/the-7-software-ilities-you-need-to-know/>
6. <https://en.wikipedia.org/wiki/ISO/IEC_9126>
7. <https://www.iso.org/obp/ui/en/#iso:std:iso-iec:25010:ed-2:v1:en>
8. <https://blog.codacy.com/iso-25010-software-quality-model>
9. <https://tuskr.app/learn/software-quality-dimensions>

---

## 0000: Functional Suitability
<!-- Functional Suitability pertains to the capability system or computer program to deliver functions that precisely address both explicit and implicit user requirements. -->
<!-- Probably should remove this as it is covered by the user stories -->

Covered by User Stories

### X ! NJ 0020:  Predefined Engine

- Description: A predefined [engine](Definitions.md#engine) MUST exist for testing and so that [Competition Developers](Actors.md#Competition-Developer) do not have to build their own.
- Success Definition: Such an [engine](Definitions.md#engine) exists.

---

## 1000: Performance Efficiency
<!-- Performance Efficiency involves the optimization of resource utilization concerning the performance output of a system or product. -->

### 1100: Time Behaviour
<!-- focuses on the system's response, processing times, and throughput rates during operational phases. -->

#### X ! CN 1110: Tournament Execution Speed

- Description: Due to [tournament](Definitions.md#tournament) structure, speed MUST be prioritized in order to allow [teams](Definitions.md#team) to have their [bots](Definitions.md#bot) run against those of other [teams](Definitions.md#team).
- Success Definition: A [tournament](Definitions.md#tournament) MUST complete within 10 minutes of the triggering [submission](Definitions.md#submission)

<!--C: See 1130 conversation -->

#### X ! CN 1120: Sanity-Default ; Match/Turn Execution Speed

- Description: [Matches](Definitions.md#match) must be quick enough to run [tournaments](Definitions.md#tournament) on a regular interval during the [competition](Definitions.md#competition).
- Success Definition: [Matches](Definitions.md#match) MUST have a default max Turn evaluation time of 200ms.

<!--C: See 1130 conversation -->
<!--NM: added "turn" to the title for clarity -->

#### S ! NCJ 1130: Match Parallelization/Concurrency

- Description: In order to fulfill speed and [competition](Definitions.md#competition) scale requirements, [matches](Definitions.md#matches) MUST have concurrency configurable to any size.
- Success Definition: The [System](Definitons.md#system) MUST be able to evaluate 4 [Matches](Definitions.md#match) at the same time.

<!-- 7150 asks for configurable parallelization, so values other than 4 will be addressed in configs. -->

#### S ! NC 1140: Sanity-Default; Submission Processing Speed

- Description: [Submission](Definitions.md#submission) speed and processing time MUST NOT be a bottleneck during a competition.
- Success Definition: Required processing of [submissions](Definitions.md#submission) such as [Tournament](Definitions.md#tournament) queuing MUST have a default of 5 seconds of a [submission](Definitions.md#submission) being received.

#### J ! CNS 1150: Web UI MUST remain responsive during all operations

- Description: The web UI MUST remain responsive during all operations.
- Success Definition: All operations occur off of the UI thread.

#### C ! ANJ 1160: Sanity-Default ; Turns MUST Take Less Than 200ms Per Bot
- Description: [Competitors](Actors.md#competitor) MUST NOT be able to DDOS (accidentally or purposefully) the system.
- Success Definition: Evalutation of a [bot's](Definitions.md#bot) code MUST have a default of 200ms per bot.

<!-- 7180 calls for this to be configurable. 1120 since matches/turns include running bots -->

#### 1170: Rendering Speed (Visualizer)

- Description: The visualizer MUST render matches efficiently enough to allow competitors and spectators to observe match execution without significant delays or interruptions.
- Success Definition: The visualizer MUST display the initial state of a completed match within 2 seconds of opening its visualization. During playback, rendering SHOULD maintain a consistent frame rate of at least 30 FPS under normal operating conditions.

#### 1180: Immediate Announcements MUST Be Posted Within 100ms From Creation
- Description: Immediate Announcements MUST Be Posted Within 100ms From Creation
- Success Definition: The [system](Definitions.md#system) MUST process and post messages within 100ms of creation, given the network can support it.

#### S ! NJC 1190: Test Start Speed

- Description: Test start speed MUST NOT be a botleneck for competitors.
- Success Definition: Tests MUST start within 10 seconds of the test being triggered by a Competitor.

### 1200: Resource Utilization
<!-- concerns the effective utilization of resources, such as CPU, memory, and network bandwidth, during system operation. -->

#### X ! SNJC 1210: Server Memory Utilization

- Description: A standard laptop which a college student might have should be able to run the [system](Definitions.md#system).
- Success Definition: The [System](Definitions.md#system) MUST be able to meet time constraints with 8 gb of RAM alloted.

<!--NM: 8GB total on the user's hardware or allocated to running The System? lower end laptops might only have 8GB total -->

#### A ! NSCJ 1220: Client Memory Utilization

- Description: Client-side resource utilization MUST remain low enough that users can operate the system alongside other commonly used applications without experiencing significant performance degradation.
- Success Definition: The web interface MUST NOT consume more than 512 MB of RAM during normal operation, excluding memory consumed by unusually large visualizations or other explicitly memory-intensive operations.

<!-- NM: client as Defined in Definitions feels like it doesn't fit in this title -->
<!-- J: the browser memory is what I think is relevant in this one. I agree with the fact that there is a definition conflict here. -->

#### X ! NSCJ 1230: Server CPU Utilization

- Description: A standard laptop which a college student might have should be able to run the [system](Definitions.md#system).
- Success Definition: The [System](Definitions.md#system) MUST be able to meet time constraints with 2 CPU cores.

<!--C: Is this also game dependent? That is, if the bots used and the game played take to long?   or do we not care at all.-->

#### N ! C 1240: Client CPU Utilization

- Description: The client SHOULD NOT utilize more CPU than necessary.
- Success Definition: The client uses less than X% of the CPU for all operations under normal circumstances.

<!--C: is our system more of a udp thing where this is a non-issue? The only dedicated clients I can think of are livestream watchers. maybe the admins? -->
<!-- NM: client as Defined in Definitions feels like it doesn't fit here -->

#### X ! CS 1250: Server Disk Space Utilization

- Description: Keeping disk space utilization low allows for more devices to run the [system](Definitions.md#system).
- Success Definition: The [System](Definitions.md#system) MUST not use more than 500MB per [team](Definitons.md#team) + 500MB.

<!--C: 100 teams is only 50GB. should be fine. as above though, ultimate log space is up to the user -->

#### N ! 1260: Client Disk Space Utilization

- Description: The client SHOULD NOT use more disk space than necessary.
- Success Definition: The client and any files it creates do not exceed XGB total.

<!-- NM: client as Defined in Definitions feels like it doesn't fit here -->
<!-- J: agreed, I am in favour of nuking this one though. -->

#### X ! NJC 1270: Server Networking Utilization

- Description: Keeping networking usage at or below expected levels for a university campus so that special measures don’t have to be taken by event organizers and university faculty.
- Success Definition: Under expected circumstances, the system:
  - produces at most 20 Mbps of network traffic
  - maintains at most 16 TCP/UDP connections
  - !VLANs!
  
<!-- NM: expanded success definition into a sentence -->
<!-- J: filled in "X" -->

#### N ! 1280: Client Networking Utilization

- Description: The client SHOULD NOT pollute its user's network with unecessary traffic.
- Success Definition: Under expected circumstances, the client:
  - produces at most X Mbps of network traffic
  - maintains at most X TCP/UDP connections

<!-- NM: client as Defined in Definitions feels like it doesn't fit here -->
<!-- J: agreed. A different word is needed -->

### 1300: Capacity
<!-- evaluates the system's maximum limits concerning parameters and its ability to meet them adequately. -->

#### X ! CNJ 1310: Number of Teams in a Competition

- Description: A [competition](Definitions.md#competition) MUST be able to be run with 100 [teams](Definitions.md#team).
- Success Definition: Time requirements MUST be met with 100 [teams](Definitions.md#team) in a [competition](Definitions.md#competition).

<!--NM: need to be careful to consider the numbers in 11XX requirements -->

#### S ! NCJ 1320: Number of Bots in a Match

- Description: To accomodate different games and formats, the [system](Definitons.md#system) MUST be able to support different amounts of [bots](Definitions.md#bot) in a [match](Definitions.md#match).
- Success Definition: The [system](Definitons.md#system) MUST be able to meet speed requirements with 10 [bots](Definitions.md#bot) in a [match](Definitions.md#match)

<!-- J: should there be a minimum capacity mentioned in this section. Just to highlight single bot matches are a requirement? -->

#### C ! SJ 1330: Number of Turns in a Match

- Description: To accomodate different games and formats, the [system](Definitons.md#system) MUST be able to support high turn counts.
- Success Definition: The [system](Definitons.md#system) MUST be able to meet speed requirements and maintain accuracy through 10000 turns.
<!-- space requirements cannot be squished to accomodate high turn games. its simply more data generated needs more storage space -->

#### S ! C 1340: Number of Tournament Runs in a Competition

- Description: In order to allow for large Competitions the [system](Definitons.md#system) MUST be able to run many Tournaments in the same Competition
- Success Definition: The [system](Definitons.md#system) MUST maintain speed and accuracy across 5000 Tournament runs.

<!--C: If each tournament run takes 1 minute, an 8 core computer dedicated to running tournaments will take 10.6 hours to run 5000 tournaments.
Also, can we "speed and accuracy across 5000 PARALLELIZED Tournament runs"
-->
<!-- J: there are more threads than cores. Also, the verbiage change makes sense. go for it. -->

#### S ! C 1350: Number of Visualizations in a Competition

- Description: The [system](Definitons.md#system) SHOULD be able to keep up with and manage all the replay data generated in a competition.
- Success Definition: The [system](Definitons.md#system) SHOULD be able to produce replay data for 500,000 matches.

<!--S: This is a big number but that's the power of multiplication so...
DISCUSS: do we need ALL the visualizations? -->
<!--C: I thought we were running each match a few times and picking one. Not that the rejects need to be kept.
and again, the ultimate space that each match takes up is up to the user. Their game size being the most significant multiplier.-->

#### S ! CJ 1360: Number of Matches in a Tournament

- Description: In order to allow for Competitions with many Teams the [system](Definitons.md#system) MUST be able to run many matches in a tournament
- Success Definition: The [system](Definitons.md#system) MUST be able to mantain speed and accuracy across 200 Matches per Tournament.

<!--C: if we are supporting 100 teams per Competition, then the number of matches becomes 4950. -->

#### J ! CS 1370: Number of Submissions in a Competition

- Description: The system should be able to scale sufficiently to handle many submissions.
- Success Definition: The system MUST be able to handle 1200 submissions without noticable performance degredation.

#### J ! CS 1380: Number of Test Matches in a Competition

- Description: The system should be able to scale sufficiently to handle many test matches.
- Success Definition: The system Must be able to handle 2400 test matches without noticable performance degredation.

#### J ! CS 1390: Number of Site Visitors

- Description: The system should be able to scale sufficiently to handle many site visitors.
- Success Definition: The system MUST be able to handle 400 site visitors at once without noticable performance degredation.

---

## 2000: Compatibility
<!-- Compatibility assesses a product, system, or component's ability to exchange information and perform its functions seamlessly within a shared hardware or software environment. -->

### 2100: Co-existence
<!-- evaluates a product's ability to operate efficiently alongside other products without adverse effects. -->

#### 2110: System Ports

- Description: In order to not conflict with other products that utilize UDP/TCP ports, this [system](Definitons.md#system) MUST be able to communicate through other UDP/TCP ports if specified.
- Success Definition: Any udp/tcp ports used by the [system](Definitions.md#system) MUST be able to be changed and SHOULD not default to unrelated [well-known ports](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers#Well-known_ports).

#### J ! NCS 2120: Dependencies

- Description: Dependencies the [system](Definitions.md#system) uses MUST all be documented in a common location, with links to their learning materials. Usage within the system MUST also be documented.
- Success Definition: A document of used dependecies, links to their learning materials, and locations used within the [system](Definitions.md#system) exists.

#### J ! NC 2130: File Storage Locations

- Description: Files related to the [system](Definitions.md#system) MUST be stored in an easy to find, common location.
- Success Definition: All files located on both servers and clients MUST be stored in a single root directory.

<!--NM: what determines a "high level"? -->
<!-- J: High level would be a top level folder. So not nested in some <project root>/sys/dir/files/matches/whee/ directory. This could certainly be worded better -->

### 2200: Interoperability
<!-- examines the seamless exchange of information and its utilization across multiple systems and software components. -->

#### N ! CJ 2210: [Engine](Definitions.md#engine) Implementation

- Description: A team of [competition developers](Actors.md#competition-developer) MUST be able to build their own [engine](Definitions.md#engine) with any programming language they chose.
- Success Definition: Engine-agnostic functionality MUST be achieved through language-agnostic APIs.

#### J ! NSC 2220: [Bot](Definitions.md#bot) Implementation

- Description: A team of [competitors](Actors.md#competitor) MUST be able to program their [bot](Definitions.md#bot) in any language they choose.
- Success Definition: An API exists for bots to interact with engine that uses a standard protocol (http/rpc/tcp/udp).

#### 2230: Web UI Can Be Used In Modern Browsers

- Description: The web interface MUST be compatible with commonly used modern web browsers to ensure that users can access the [system](Definitions.md#system) without requiring a specific browser or manually configuring their browsing environment.
- Success Definition: All core functionality MUST work in the latest two stable releases of Google Chrome, Mozilla Firefox, Microsoft Edge, and Apple Safari. No browser-specific configuration or extensions MUST be required to use the system.

#### N ! C 2240: Standardized Data Transmission Protocol Between Services

- Description: Services MUST use a standardized protocol to communicate between themselves.
- Success Definition: The services use exactly one documented protocol for intercommunication.

#### J ! C 2250: Data Transmission Reliability

- Description: Critical communication in the system MUST receive an acknowledgment that all data was received, or it will retry.
- Success Definition: N/A

<!--C: ack -> acknowledgment -->

#### J ! SCN 2260: File Format

- Description: Files created MUST use common file formats or custom formats.
- Success Definition: All files created use common file formats or well-defined and well-documented formats designed for the system.

#### J ! C 2270: API Spec (Swagger, Postman Collection, etc)

- Description: Clear API definitions MUST exist.
- Success Definition: Any and all services that have an API also have clear, documented endpoints with expected request and response

---

## 3000: Usability
<!-- Usability assesses the ease and effectiveness users can achieve predefined goals using a product or system. -->

### 3100: Recognizability
<!-- examines the user's ability to discern the product's suitability for their requirements. -->

#### C ! SNJ 3110: Project Repository Visibility

- Description: As a free and open-source system, it is important that the code can be viewed.
- Success Definition: The system code MUST be visible in a public repository.

#### 3120: Project Advertisement

##### C ! SNJ 3121: Searchability

- Description: As public repositories are searchable by search engines and chatbots, it is important that the project can be found.
- Success Definition: The repository landing page SHALL contain descriptions and markers detailing the problems and solutions involved with the project.

##### C ! NJ 3122: Engagement

- Description: It is important to have engaging visuals and quick overviews of solutions the project provides.
- Success Definition: The repository landing page and/or README contains attention-grabbing visuals and curiosity-gratifying highlights.

#### J ! SC 3130: User Interface MUST Have Clear Navigation Headings For Core Functionality 

- Description: User Interface MUST have clear navigation headings for core functionality.
- Success Definition: Someone not "in" on the project can navigate it (user acceptance testing).

<!-- NM: current success definition is hard to evaluate concretely; would be fine using the title/description for it -->

#### N ! CJ 3140: System MUST Have A Migration Guide For Developers Using Similar Systems

- Description: Users who want to use the system may have already used a similar system.
- Success Definition: Documentation MUST exist explaining the parallels between the system and others (e.g. Byte-le Royale or Mechmania).

### 3200: Learnability
<!-- evaluates the ease of learning to use the product or system effectively, particularly in emergencies. -->

#### 3210: Contribution and Development Guide

- Description: [System developers](Actors.md#system-developer) MUST be able to rely on project documentation for understanding and contributing to the project.
- Success Definition: There MUST exist up-to-date repository documentation that covers 100% of the procedures required to build, run, make changes to, and validate [system](./Definitions.md#system) components.

#### 3220: Competition Setup/Development

- Description: [Competition developers](Actors.md#Competition-Developer) with at least an upper level collegiate computing background MUST be able to set up and design a [competition](Definitions.md#competition).
- Success Definition: The [system](Definitions.md#system) MUST provide recommendations and documentation that guides [competition developers](Actors.md#Competition-Developer) through [competition](Definitions.md#competition) set up and implementation.

#### 3230: Competition Administration

- Description: [Competition hosts](Actors.md#Competition-Host) with at least an upper level collegiate computing background MUST be able to administer a [competition](Definitions.md#competition).
- Success Definition: The [system](Definitions.md#system) MUST provide documentation that guides [competition hosts](Actors.md#Competition-Host) through [competition](Definitions.md#competition) administration tools and their uses.

#### C ! NJ 3240: Engine Development

- Description: [Competition developers](Actors.md#Competition-Developer) with at least an upper level collegiate computing background should be able to build a game using the provided engine.
- Success Definition: The [system](Definitions.dm#system) MUST provide documentation for development using the provided [engine](Definitions.md#engine).

#### C ! J 3250: System MUST Have A "Getting Started" Guide 
- Description: Big systems can be hard to enter. We should lower the threshold.
- Success Definition: Included in the project files and in the public repository, there MUST be a "Getting Started" guide.

#### X ! ACJ 3260: Samples & Examples (a competition that works and could host a tournament, plug and play)

- Description: The [system](Definitions.dm#system) SHALL provide a ready made solution that can host a tournament with no additional work required beyond install and configuration.
- Success Definition: Such a solution exists.

#### X ! ACJ 3270: Common Functionality

- Description: If there is a common way other programs do something, the [system](Definitions.dm#system) SHOULD do it the same way.
- Success Definition: Self Defining

#### J ! NC 3280: External Tool Usage, Purpose, and Learning Resources

- Description: Where external tools are used, their purpose and implementation MUST be explained in a supporting document, which itself MUST link learning resources for said external tools.
- Success Definition: Such documentation exists.

#### J ! NC 3290: Runbooks For Common Issues

- Description: Issues that seem reasonable enough to arise MUST have documentation that details: what the symptoms are, how to fix it, and estimated time to fix.
- Success Definition: Such documentation exists.

### 3300: Operability
<!-- measures the ease of operation and control of the product or system. -->

#### 3310: Competitor Submission

- Description: [Competitors](Actors.md#competitor) with no prior knowledge of the [system](Definitions.md#system) MUST be able to implement and submit a [bot](Definitions.md#bot) to the [competition](Definitions.md#competition) before it ends.
- Success Definition: The [system](Definitions.md#system) MUST provide documentation that guides [competitors](Actors.md#competitors) through the process of implementing and submitting a [bot](Definitions.md#bot).

#### X ! JC 3320: Key Binds

- Description: The operational parts of the [system](Definitions.md#system) SHOULD be key bindable (configurable or static?)
- Success Definition: Given menus and selection, there SHOULD be options to bind them to keys.


#### N ! CJ 3330: Client Updates

- Description: Changing releases or release versions MUST NOT involve manual file manipulation.
- Success Definition: The user can update/downgrade the system without moving, copying, or deleting files manually.

#### X ! C 3340: Running Tournaments

- Description: Running a [tournament](Definitions.md#tournament) SHALL be easy and simple.
- Success Definition: There SHALL be an easy and complexity-reducing method to run [tournaments](Definitions.md#tournament) with various parameters.

<!-- J: "Complexitry-reducing method" ... What is meant by this? The tense is confusing in this definition -->

#### J ! C 3350: Media Controls For Test Submissions

- Description: Media controls for test submissions SHOULD use standard icons.
- Success Definition: Reviews from other [System Developers]() agree that the icons are standard or agree that it is exempt.

#### J ! C 3360: User Visual Feedback

- Description: Actions taken in the user interface MUST have clear visual feedback.
- Success Definition: Reviews from other [System Developers]() agree that the feedback is clear.

#### J ! C 3370: Authentication Access In The User Interface

- Description: Authentication MUST be accessible from everywhere in the user interface.
- Success Definition: Authentication MUST be accessible from everywhere in the user interface.

#### J ! C 3380: External Tools

- Description: External tools MUST be accessible from the admin user interface.
- Success Definition: Such methods to access external tools from the admin user interface exist.

#### X ! JC 3390: Maximum Clicks to Operation

- Description: The [system](Definitions.md#system) SHOULD be designed that no feature is accessed behind more than 3 clicks from the landing page.
- Success Definition: The [system](Definitions.dm#system) is designed in such a manner.

### 3400: User Error Protection
<!-- gauges the system's safeguards against user errors to minimize their occurrence and impact. -->

#### 3410: Administration Safety

- Description: Administration actions that are difficult to reverse MUST provide a safety feature.
- Success Definition: Administration actions with serious consequences MUST ask for confirmation and provide an in-depth review of the action.

#### 3420: Input Validation

##### X ! JC 3421: User

- Description: The user interface MUST prevent invalid or malformed input from being submitted when the input can be validated locally.
- Success Definition: All user input fields MUST have defined validation rules, and invalid submissions MUST display an actionable error message without discarding valid user input.

##### C ! J 3422: Server

- Description: The server MUST prevent invalid or malformed input recieved from being entered or executed.
- Success Definition: All types of communications MUST have defined validation rules, and invalid submissions MUST return a failure with a fail code. Potentially malicious communications SHALL also be posted to the administration team. 

#### C ! J 3430: Destructive Action Prevention

- Description: Users MUST be protected against accidentally triggering destructive or irreversable actions.
- Success Definition: Destructive actions MUST require explicit confirmation, and the confirmation MUST identify the affected resource(s) and the consequences of the action along with a timer.

#### X ! CJ 3440: Unsaved Changes Warning

- Description: Users SHOULD be warned when navigating away from a page containing unsaved changes.
- Success Definition: Navigating away from a page with unsaved changes MUST trigger a warning that allows the user to remain on the page or discard the changes.

#### X ! CJ 3450: Duplicate Action Prevention

- Description: The system MUST protect against accidental duplicate submissions of operations that create or modify resources.
- Success Definition: Repeated submission of the same operation within its processing window MUST NOT create duplicate resources or execute the operation more than once when the operation is intended to be idempotent.

#### X ! CJ 3460: Safe Defaults

- Description: Configurable interfaces SHOULD use defaults that minimize the likelyhood of unintended consequences.
- Success Definition: All configruable options MUST have documented defaults, and defaults for consequential operations MUST favor safe behavior over destructive or irreversible behavior.

#### X ! CJ 3470: Prevention of Accidental Configuration Changes

- Description: Configuration interfaces SHOULD make it difficult to change critical settings accidentally.
- Success Definition: Critical configuation changes MUST be distinguishable from ordinary settings, and unsaved changes MUST NOT silently replace the last saved configuration

#### X ! CJ 3480: Live Configuration Changes

- Description: Configuration changes MUST NOT impact the functionality of the (system)[./definitions.md#system] if it is running.
- Success Definition: Configuration changes that are unsafe to make while the (system)[./definitions.md#system] is running MUST be segregated. Such changes MUST be queued for a restart and MUST notify the user that changes will occur when a restart is completed.

#### X ! JC 3490: Confirmation of Successful Operations

- Description: The system MUST clearly distinguish completed operations from pending, failed, or partially completed operations.
- Success Definition: Every user-initiated operation that changes persistent state MUST provide visible feedback reflecting its actual outcome. 

### 3500: UI Aesthetics
<!-- evaluates the aesthetic appeal of the user interface and its impact on user engagement. -->

#### 3510: Theming

- Description: Themes help keep the UI cohesive and intuitive.
- Success Definition: Frontend components MUST rely on theming to add colors to the UI.

#### X ! C 3520: Responsive Layout

- Description: Users' display hardware may vary, so frontend components MUST respond to different window shapes and sizes.
- Success Definition: Reasonable window sizes MUST not impact the user experience.

<!-- J: We should define exact min and max dimensions we support so that we can test against this. (maybe re-use the dimensions in 3550) -->

#### N ! JC 3530: Consistent Visual Style for Important UI Elements

- Description: Important UI elements such as warnings and errors MUST be displayed in a consistent visual style (e.g. all warnings are yellow, all errors are red).
- Success Definition: All such UI elements are displayed as such.

#### N ! CJ 3540: Adherence to System Theme

- Description: The default UI configuration MUST adhere to the users' system theme (light/dark).
- Success Definition: The UI is capable of detecting and adapting to its user's system theme.

#### C ! J 3550: Readability

- Description: Text and data displayed by the user interface MUST remain readable under supported display configruations.
- Success Definition: Text and data remain readable and meaningful in resolutions between 640x480 (3:4) and 4096x2160 (16:9).

#### X ! JC 3560: Empty State Presentation

- Description: Pages without available data SHOULD explain why no data is displayed and how users can proceed.
- Success Definition: All core pages that can legitimately contain no data MUST display an explanatory empty state instead of an unexplained blank area.

#### X ! JC 3570: Loading State Presentation

- Description: The user interface MUST communicate when content or operations are loading.
- Success Definition: Operations that take >500ms MUST provide a visible loading indicator, and operations whose duration cannot be estimated MUST NOT display misleading completion estimates.

#### C ! J 3580: UI Tools by User Type

- Description: Users SHALL be shown relevant UI features according to their role. Where possible, identical tools between user types SHOULD be placed in the same location.
- Success Definition: Self Defining.

### 3600: Accessibility
<!-- evaluates the product's usability across various user characteristics and capabilities. -->

#### 3610: High Contrast Theme

- Description: High contrast themes can help users with vision impairments.
- Success Definition: Frontend components MUST have a high contrast theme.

#### 3620: Dark & Light Modes

- Description: Light and dark color schemes can be used to accommodate various accessibility needs and reduce eye strain.
- Success Definition: Frontend components MUST have a light and dark mode.

#### X ! 3630: ScreenReader Compatability

- Description: UI components SHOULD be ScreenReader compatable. (Distant future?)
- Success Definition: N/A

<!-- J: This needs more infomation imo --> 

#### X ! JC 3640: Color-Independent Information

- Description: Information MUST NOT be communicated via color alone.
- Success Definition: Status indicators, charts, validation messages, and match outcomes MUST include an additional distinguishing feature, such as text, icons, patterns, and shapes.

#### N ! JC 3650: Keyboard/No-Pointer Accessbility

- Description: All core functions SHOULD be accessible without using a pointer.
- Success Definition: Users can use their keyboard to navigate the UI (e.g. tabbing through form fields).

#### X ! JC 3660: Visible Focus Indicators

- Description: Interactive elements MUST provide a visible indication of keyboard focus.
- Success Definition: Every keyboard-focusable interactive element MUST have a visible focus indicator that remains distinguishable against its background in both light and dark themes.

---

## 4000: Reliability
<!-- Reliability focuses on the dependability of a system, product, or component in executing predefined functions under stipulated conditions. -->

### 4100: Maturity
<!-- evaluates the readiness of a system, product, or component to meet reliability needs satisfactorily. -->

#### J ! NC 4110: Release Model

- Description: Users MUST have the choice of what release to use.
- Success Definition: The system MUST have a Beta/Nightly, a Release Candidate, and a Production, releases; releasing features through each previous step before the next.

#### J ! C 4120: SemVer MUST Be Used As The Versioning Standard

- Description: [Semantic Versioning](https://semver.org/) MUST be used to ensure that breaking changes are clearly advertised.
- Success Definition: Semantic Versioning is used.

#### J ! C 4130: Performance Monitoring

- Description: Metrics and traces MUST be available to [Competition Hosts]() and [DBAs]() to track system performance.
- Success Definition: Looking at the [System]() from a  [Competition Host]() and [DBA]() access level allows metrics and traces to be seen.

<!--C: available to who? -->

##### J ! C 4131: Performance Phone-Home Option MUST Exist For Users To Opt Into

- Description: Basically a user experience program. 
- Success Definition: Such an option exists.

<!--C: can we have a little more description? for those no know? (me) -->

#### J ! C 4140: User Feedback

- Description: Issues MUST be able to brought to the system developers. 
- Success Definition: Such a procedure or method exists.

##### J ! C 4141: Sending Crash Logs

- Description: In the event of an unexpected crash, there MUST be a way to get logs to the system development team for future fixes.
- Success Definition: Such an option exists.

#### J ! C 4150: Forward Compatibility

- Description: System updates SHOULD NOT break the compatibility of artifacts (replays, saves, etc.) generated by older versions.
- Success Definition: Updates which are known to break compatibility MUST be noted in changelog and increment SemVer major version number.

##### J ! C 4151: Migration Tooling SHOULD Exist For Breaking Changes

- Description: In the event of a breaking change, there SHOULD be tooling to help support migrating old data and systems.
- Success Definition: Tooling of that nature is developed before releasing a breaking change.

### 4200: Availability
<!-- assesses the operational state and accessibility of a system, product, or component. -->

#### 4210: System Runtime

- Description: The [system](Definitions.md#system) MUST remain stable within expected [competition](Definitions.md#competition) durations.
- Success Definition: The [system](Definitions.md#system) MUST be able to run continually without notable degradation for 72 hours.

### 4300: Fault Tolerance
<!-- gauges the system's operational continuity despite potential hardware or software faults. -->

#### 4310: Exception Handling

- Description: Exceptions SHOULD be handled safely and gracefully.
- Success Definition: Exceptions SHOULD NOT exhibit undefined behavior or crash the program without need.

#### 4320: Internet Outages

##### 4321: Brief Outages

- Description: Brief internet outages MUST NOT dramatically impact performance.
- Success Definition: The [system](Definitions.md#system) MUST be implemented in a way that brief connectivity disruptions do not cause cascading failures.

##### 4322: Extended Outages

- Description: Extended internet outages MUST NOT cause [competition](Definitions.md#competition) failure.
- Success Definition: Tournament running MUST be able to run independently of internet, and [competitors](Definitions.md#competitor) MUST be able to submit files through physical thumb-drives, while maintaining data security, assuming an in person [competition](Definitions.md#competition).

#### J ! C 4330: System Isolation

- Description: Failure of one component MUST NOT cause a failure of the entire system. 
- Success Definition: N/A

#### J ! C 4340: Hardware

- Description: This software will have no influence over hardware. There is nothing that can be done.
- Success Definition: N/A

#### J ! C 4350: Replica Options MUST Be Available

- Description: The system MUST be able to be configured to allow fail-over options without data corruption.
- Success Definition: N/A

### 4400: Recoverability
<!-- evaluates the system's capability to retrieve data following interruptions or failures. -->

#### 4410: Retry Policies

- Description: Operations SHOULD be idempotent and have retry policies in the event of a potential transient error.
- Success Definition: Potential areas for retry policies MUST be reviewed and evaluated during merge requests.

#### J ! C 4420: Restarting

- Description: The competition MUST be able to be restarted from a recent state
- Success Definition: In the event of a failure the system MUST be able to be restarted while maintaining the history of matches which have already fully executed.

##### J ! C 4421: Restart Isolation Part One

- Description: failed components SHOULD be able to be restarted with no impact to other components.
- Success Definition: N/A

##### J ! C 4422: Restart Isolation Part Two

- Description: failed components MUST be able to be restarted minimal impact to other components.
- Success Definition: N/A

#### J ! C 4430: Internet Outages

- Description: The system MUST be able to be moved to another network in the case of outages.
- Success Definition: N/A

#### J ! SCA 4440: Match/Round Continuation

- Description: Matches and Rounds which are interrupted SHOULD be able to be picked up from existing data without requiring a full re-run of the Match/Round.
- Success Definition: Logic exists to support the continuation of a Match or Round in progress.

#### J ! SCA 4450: Tournament Continuation

- Description: Tournaments which are interrupted SHOULD be able to be picked up from existing data without requiring a full re-run of a Tournament.
- Success Definition: Logic exists to support the continuation of a Tournament in progress.

---

## 5000: Security
<!-- Security refers to protecting information and data from potential security vulnerabilities. -->

### 5100: Confidentiality
<!-- focuses on ensuring that data remains accessible only to authorized individuals. -->

#### 5110: Database Access

- Description: As non-[competition DBAs](Actors.md#competition-dba-database-administrator) MUST NOT have access to the [competition](Definitions.md#competition) database, the [system](Definitions.md#system) MUST provide easy ways to audit permissions.
- Success Definition: Tools exist that allow for easy auditing of database permissions.

#### S ! CJ 5120: Hash & Salt Passwords

- Description: Passwords MUST be stored in a secured manner.
- Success Definition: The System MUST have a system for hashing and salting passwords.

#### X ! CJ 5130: Inter-Team Confidentiality

- Description: Competetors MUST NOT be able to access data that is not their own.
- Success Definition: Security measures are in place to restrict data access / modification based on identity.

<!-- a competitor should only be able to see restricted data for their own team -->

##### S ! C 5131: Submission Source Code

- Description: Submission source code MUST only be accesible to members of the submitting team
- Success Definition: An access control system MUST be implemented which ensures separation of access to submissions.

<!-- J: What about the competition hosts? -->

##### S ! C 5132: Test Confidentiality (test results, logs, etc.)

- Description: Tests MUST remain confidential and only accessible to members of the team which initiated the Test.
- Success Definition: An access control system MUST be implemented which ensures separation of access to Tests generated by Tests.

<!-- J: What about competition hosts? -->

#### S ! CJ 5140: Admin/Host Data (admin dashboard?)

- Description: Administrative data MUST remain confidential and only accessible to Competition Hosts
- Success Definition: An access control system MUST be implemented which ensures authorization and authentication for access to Host data

#### S ! CJ 5150: Spectator Access

- Description: Spectators MUST NOT have access to private or confidential admin or team data.
- Success Definition: Authentication and authorization MUST be verified before private or confidential information is shown.

#### X ! CJ 5160: API Confidentiality

- Description: APIs SHALL NOT expose confidential competition data to unauthorized endpoints.
- Success Definition: Endpoints MUST be authorized before data transmission.

#### X ! CJ 5170: Least Access

- Description: Data SHALL remain as confidential as possible.
- Success Definition: Logs SHALL NOT be visible to any endpoints, services, or users that do not require them.

### 5200: Integrity
<!-- data should be trustworthy, complete, and remain stable unless intentionally changed. evaluates the system's capability to prevent unauthorized access or modification to data and programs. -->

#### X ! J 5210: Containment

- Description: Because breaches are bound to occur, separating components out into separate environments helps to mitigate impact.
- Success Definition: A single security breach MUST NOT incur total access to the system.


#### C ! SJ 5220: Database Safety

- Description: The database MUST protect itself from common and well known security threats.
- Success Definition: Anytime data is being entered into the database it MUST be scrubbed for SQL injection / malformed data / corrupted data / incomplete transmission.

#### X ! SJC 5230: Submission Integrity

- Description: A single submission MUST NOT change from the time it was submitted.
- Success Definition: The code of each individual submission MUST be hashed in order to verify its integrity.

#### S ! JC 5240: Match & Round Integrity

- Description: Match and Round data MUST NOT change from the time it was generated
- Success Definition: Important match data MUST be hashed in order to verify its integrity.

### 5300: Non-repudiation
<!-- ensures that actions or events can be irrefutably proven to have occurred. -->

#### 5310: Logs

##### 5311: Central Log Storage

- Description: A central, queryable, log system MUST exist.
- Success Definition: Such a system is included.

##### 5312: Exceptions

- Description: All methods MUST log failures and exceptions to a common location.
- Success Definition: Code audit validates that this is true.

##### 5313: Context

- Description: Logs SHOULD carry application context such as endpoint, user, class, and method.
- Success Definition: Code audit validates that this is true.

##### 5314: Format

- Description: Logs MUST use structured logging with lower case field names for indexing.
- Success Definition: Code audit validates that this is true.

##### 5315: Functions

- Description: All methods SHOULD log parameters and response at a trace level or above.
- Success Definition: Code audit validates that this is true.

##### 5316: Levels

- Description: Log levels SHOULD be used in accordance with this document: <https://betterstack.com/community/guides/logging/log-levels-explained/>.
- Success Definition: Log levels MUST be reviewed and evaluated during merge requests.

##### 5317: Distribution

- Description: All logs SHOULD be sent to a centralized log storage system. Exclusion of any logs MUST be documented.
- Success Definition: Logs from every service are seen in the centralized log storage system.

#### 5320: Metrics

##### 5321: Central Metrics Storage

- Description: A central, queryable, metrics system MUST exist.
- Success Definition: Such a system is included.

#### 5330: Traces

##### 5331: Central Traces Storage

- Description: A central, queryable, trac system MUST exist.
- Success Definition: Such a system is included.

#### 5340: Alerts

##### J ! 5341: Context

- Description: Alerts SHOULD carry application context such as endpoint, user, class, and method.
- Success Definition: Code audit validates that this is true.

##### J ! C 5342: Exception Notifications

- Description: Exceptions MUST notify administrators.
- Success Definition: Administrators are notified when an exception occurs.

##### 5343: Security Event Notifications

- Description: Basic security events such as multiple failed logins SHOULD generate notifications for Competition Hosts to see.
- Success Definition: A mechanism for generating notifications caused by security events exists or is agreed upon to be unneeded.

### 5400: Accountability
<!-- refers to the traceability of unauthorized actions back to their originator. -->

#### 5410: User Identifier In Logs

- Description: User information helps trace actions to users.
- Success Definition: Logs MUST contain user identity, if available.

#### 5410: Component Identifier In Logs

- Description: Identity information helps trace actions to users.
- Success Definition: Logs MUST contain component identity, if available.

### 5500: Authenticity
<!-- concerns the verification of a subject or resource's identity. -->

#### 5510: Login System

##### X ! 5511: Individual Competitor Login (Discuss w/ Jean & co.)

- Description: Each competitor MUST have their own account associated with their respective team.
- Success Definition: N/A

##### X ! 5512: User Authentication

- Description: User authentication is important to limit foul play between competitors.
- Success Definition: Users accessing system components SHOULD authenticate with username and password.

<!-- J: When would it be okay for users to access system components without authentication? -->

#### 5520: Identity

##### 5521: Identity Server

- Description: Identity server for validating identity, for all the other authentication requirements.
- Success Definition: An identity server MUST exist.

##### N ! SCJ 5522: Identity Verification for User Actions

- Description: The user MUST verify their identity before they can take priveleged actions.
- Success Definition: The system verifies users' identities before it allows them to act upon it.

##### X ! JC 5523: Identity Verification for Calls to Components

- Description: Applications and APIs MUST interface with the identity server to ensure integrity.
- Success Definition: N/A

#### 5530: Authorization

##### S ! CAJ 5531: User Access Scopes

- Description: A user MUST only be able to access the confidential data and resources which they are authorized for.
- Success Definition: User Access Scopes MUST be defined and enforced.

##### A ! CJ 5532: Component Access Scopes

- Description: A component MUST only be able to access the confidential data and resources which they are authorized for.
- Success Definition: Component Access Scopes MUST be defined and enforced.

---

## 6000: Maintainability
<!-- Maintainability evaluates a product or system's ease of modification to enhance, correct, or adapt to environmental or requirement changes. -->

### 6100: Testability
<!-- concerns the effectiveness of establishing test criteria and conducting tests to ascertain compliance. -->

#### 6110: Test Execution

- Description: [System developers](Actors.md#system-developer) MUST be able to execute a test build using a single documented script or container.
- Success Definition: A single documented script or container exists which satisfies the above condition.

#### 6120: Automated Test Execution

- Description: The test suite SHOULD be executed by an automated process (e.g. a Forgejo/GitHub Action triggered on pull request).
- Success Definition: Repositories are audited for automated testability on a regular basis and exemptions are documented with justification.

#### 6130: Applying Code Changes

- Description: [System developers](Actors.md#system-developer) MUST be able to apply and test code changes locally.
- Success Definition: [System](Definitions.md#system) components MUST be able to be built, run, tested, and validated without manual file manipulation.

#### 6140: Local Validation

- Description: [System developers](Actors.md#system-developer) MUST be able to run the complete suite of local validation checks (such as tests and linting).
- Success Definition: A single documented command or script exists which satisfies the above condition.

#### 6141: Select Local Validation

- Description: [System developers](Actors.md#system-developer) MUST be able to run select local validation checks (such as tests and linting).
- Success Definition: A single documented command or script exists which satisfies the above condition.

#### J ! CS 6150: Components SHOULD be Testable Separately

- Description: Components SHOULD be testable separately.
- Success Definition: Any component can be tested separatly or is agreed upon to be exempt.

#### J ! CS 6160: A Test Plan Document That Covers Manual Test Cases MUST Exist

- Description: A test plan document that covers manual test cases MUST exist.
- Success Definition: Document(s) exist.

#### J ! CS 6170: Test Coverage

- Description: The system MUST have sufficient automated test coverage to detect regressions in core functionality.
- Success Definition: All core functionality MUST have corresponding automated tests, and test coverage MUST be reported during automated validation.

#### J ! CS 6180: Verbosity

- Description: Tests returning as anything other than success MUST report in a verbose manner, with descriptions and locations.
- Success Definition: All tests satisfy the above condition.

### 6200: Modularity
<!-- assesses the extent to which system components can be altered with minimal impact on others. -->

#### A ! SJC 6210: Separation of Responsibilities

- Description: Each module MUST have a clearly defined responsibility, and unrelated functionality SHOULD NOT be combined into the same module.
- Success Definition: Each module MUST have a documented purpose, and code review MUST identify and justify modules that contain unrelated responsibilities.

#### A ! SC 6220: Loose Coupling

- Description: Modules MUST minimize dependencies on the internal implementation details of other modules.
- Success Definition: Modules MUST interact through defined interfaces rather than directly accessing or modifying the internal state of other modules.

<!-- J: "MUST minimize" is hard to concretely act on. I recommend using "SHOULD NOT" or "MUST NOT" depend on the... -->

#### S ! C 6230: Separation of Dependencies

- Description: Modules SHOULD be designed such that they can run without the need of other unrelated modules (ie: games can run without web frontend logic online)
- Success Definition: Modules SHOULD be able to be spun up and tested without requiring the entire system.

<!-- J: 6150? 6190? What's the difference between these three? -->
<!-- N: agree with J; 6150/6190 feel like consequences of modularity, so I removed 6190 (written by me) in favor of this one -->

#### N ! C 6240: Blackbox

- Description: [Matches]() MUST be simulatable without knowledge of a [game's]() rules (i.e. different games should not require changing the [match]() simulator).
- Success Definition: The [match]() simulator is tested to run multiple types of games (singleplayer, multiplayer player-versus-player).

<!-- J: This feels too narrow as it should apply throughout all components in the system -->

#### X ! CJ 6250: Global Variables

- Description: Global variables (storage, data, objects...) SHALL NOT exist, so as to maintain (system)[] stability.
- Success Definition: Global variables do not exist.

#### X ! CJ 6260: Data Handling

- Description: Databases SHALL be touched only by dedicated modules.
- Success Definition: Only modules agreed upon by the team touch the database(s).

#### X ! C 6270: Module Testing

- Description: Modules MUST be able to be tested on their own, without the use of other modules.
- Success Definition: N/A

<!-- J: 6150? 6190? 6230? How many times did we write this?! -->

### 6300: Reusability
<!-- concerns the potential for assets to be utilized across multiple systems. -->

#### A ! 6310: Reusable Core Libraries

- Description: Functionality that is useful across multiple parts of the system SHOULD be implemented as reusable libraries rather than duplicated implementations.
- Success Definition: Common functionality used by two or more components MUST be provided by a shared implementation unless a documented technical reason justifies duplication.

<!-- J: Are we sure we want to do it on 2 and not 3? I think the threshold was recommended to be 3 in "The Pragmatic Programmer" -->

#### A ! J 6320: Duplicate Logic Prevention

- Description: The system SHOULD minimize duplicated logic to ensure that corrections and improvements can be applied consistently.
- Success Definition: Newly introduced logic MUST be checked against existing implementations of equivalent functionality. Identified duplication MUST either be consolidated into a shared implementation or accompanied by a documented justification for maintaining separate implementations.

#### S ! J 6330: UI/UX Reusability/Consistency

- Description: UI/UX elements SHOULD have shared templates to help ensure a unified design language.
- Success Definition: UI templates exist or is agreed upon to be unneeded.

#### S ! J 6340: Tournament & Bracket Logic

- Description: Tournament and Bracket logic MUST be separate from Game logic such that it can be reused by multiple Games.
- Success Definition: Tournament/Bracket logic and Game logic are independent.

#### J ! 6350: Core Template

- Description: A standardized template/abattraction MUST exist for container (using C4 diagram definition) implementation.
- Success Definition: Such an abstraction or template exists.

#### C ! 6360: Game Repo

- Description: There SHOULD be a space for users to submit their (game)[] and (tournament)[] structure for use by other users. (licensing)
- Success Definition: N/A

<!-- J: What do you mean by this? -->

### 6400: Analysability
<!-- evaluates the effectiveness of impact assessments on planned changes and the system's diagnosability for deficiencies. -->

#### A ! JN 6410: Consistent Code Style

- Description: Source code MUST follow consistent formatting and naming conventions to reduce the effort required to understand and review changes.
- Success Definition: Automated formatting and linting MUST validate the applicable coding standards during logical evaluation and continuous integration.

#### A ! JN 6420: Dependency Visualization

- Description: The system MUST provide a means of understanding dependencies between its major components and modules.
- Success Definition: An up-to-date automatically generated dependency report / diagram MUST be available to system developers.

#### 6430: Dependency Documentation

- Description: Modules MUST self-document which other modules they are dependent on.
- Success Definition: This documentation exists.

#### J ! N 6440: Static Code Analysis

- Description: Static Code Analysis MUST be built into our merge pipelines to assert thresholds in the following categories: Cognitive Complexity, Cyclomatic Complexity, Maintainability Index, Test Coverage, and Mutation. 
- Success Definition: Thresholds are set and analysis is run on every PR/MR.

### 6500: Modifiability
<!-- examines the ease of system modification without compromising quality. -->

#### A ! JN 6510: Configuration-Driven Game Rules

- Description: Competition developers SHOULD be able to modify game parameters and rules that are intended to be configurable without changing the shared engine implementation.
- Success Definition: An example competition MUST demonstrate changing documented configurable game parameters through configuration or game-specific code without modifying the shared engine.

#### A ! JN 6520: Extensible Game Engine Interfaces

- Description: The game engine MUST provide documented extension points that allow competition developers to implement game-specific behavior without modifying unrelated engine functionailty.
- Success Definition: A new example game MUST be implementable using the documented extension points without changes to the shared game engine's internal implementation. 

#### J ! N 6530: Miller's Law-Based Flow Analysis

- Description: Miller's Law (people can generally keep 5-9 things in working memory) SHOULD be used to dictate method and flow of application. Basically, How much is required to know to make a change with confidence?
- Success Definition: Looking at 9 or fewer components SHOULD be sufficient to make a change with confidence.

#### S ! NJ 6540: Configuration

- Description: System parameters SHOULD be configurable rather than hard coded.
- Success Definition: Configuration file(s) MUST be defined and referenced.

---

## 7000: Portability
<!-- Portability evaluates a system, product, or component's ease of transfer between different environments. -->

### 7100: Adaptability
<!-- examines the system's ability to adapt to diverse or evolving hardware, software, and usage environments. -->

#### 7110: Operating Systems

- Description: The [system](Definitions.md#system) SHOULD work on all major operating systems (Windows, Linux, TempleOS, macOS...)
- Success Definition: The [system](Definitions.md#system) works on all major operating systems.

#### 7120: Host Machine Migration

- Description: Instances where a [competition](Definitions.md#competition) needs to be moved to another host machine SHOULD be accounted for.
- Success Definition: Given relevant data files a [competition](Definitions.md#competition) SHOULD be able to be stopped, migrated, and restarted on a different host machine.

#### 7130: Flexibility

- Description: The [system](Definitions.md#system) SHOULD be provided as raw files
- Success Definition: The [system](Definitions.md#system) is accessible as raw files

#### 7140: Max Resource Utilization MUST be Configurable

- Description: The [system](Definitions.md#system) MUST limit its own resource utilization and the degree to which it does MUST be configurable.
- Success Definition: The [system](Definitions.md#system) has configurable values that limit utilization of different resources (CPU, disk, etc.).

#### 7150: Degrees Of Parallelization

- Description: The degree to which parallelized [system](Definitions.md#system) functionalities are parallelized MUST be configurable.
- Success Definition: Parallelized [system](Definitions.md#system) functionalities have configurable values that affect their degree of parallelization.

#### 7160: Environment Configuration

- Description: The system MUST allow environment-specific settings to be configured without modifying application source code.
- Success Definition: A system developer MUST be able to change environment-specific settings through configuration files and/or environment variables without rebuilding the application.

#### 7170: Data Export

- Description: Data in the database MUST be easily recoverable and transferable.
- Success Definition: Options to recover data without running the [system](Definitions.md#system) to make data recoverability simple and transferable exist.

#### 7180: Timeout Thresholds MUST Be Configurable

- Description: Slow hardware may not be able to run [matches]() fast enough to test [bots]().
- Success Definition: Timeout thresholds MUST use a configurable value.

#### 7190: Configurable Data Retention Features

- Description: Data retention features SHOULD be configurable. 
- Success Definition: Such functionality exists or is agreed upon to be unneeded.

### 7200: Installability
<!-- evaluates the system's success in installation and uninstallation processes. -->

#### 7210: Installer

- Description: The [system](Definitions.md#system) SHOULD have an installer.
- Success Definition: The download comes with an executable installer or is agreed upon to be unneeded.

#### 7220: Uninstaller

- Description: The [system](Definitions.md#system) SHOULD have an uninstaller.
- Success Definition: The install comes with an executable uninstaller to clean up everything or is agreed upon to be unneeded.

#### 7230: Skill

- Description: The [system](Definitions.md#system) SHOULD be installable by someone with at least an upper level collegiate computing background given install documentation.
- Success Definition: Given install documentation, a person familiar with computer systems MUST be able to install the [system](./Definitions.md/system).

#### 7240: Local Environment

- Description: [System developers](Actors.md#system-developer) MUST be able to set up a fully functioning local environment.
- Success Definition: A single documented script or procedure MUST exist that satisfies the above condition.

#### 7250: Automated Installer/Uninstaller Creation

- Description: If the [system](Definitions.md#system) is installed/uninstalled by a separate executable, then the creation of that executable SHOULD be automated with a script.
- Success Definition: A script that creates the installer/uninstaller exists or is agreed upon to be unneeded.

#### 7260: Installation Reproducibility

- Description: Installing the system on equivalent supported environments MUST produce functionally equivalent installations.
- Success Definition: Following the installation guide on two clean, equivalent environments MUST result in both installations passing the same baseline validation tests.

#### 7270: Any Manual Installation Dependencies MUST Be Documented And An Installation Guide MUST Exist

- Description: External tools may be needed to set up and use the system they MUST be clearly documented with installation guides.
- Success Definition: Installation guides MUST exist for all manual installations.

#### 7280: Portable Installation

- Description: A prepackaged portable installation SHOULD be made available.
- Success Definition: Exists or is agreed upon to be unneeded.

### 7300: Replaceability
<!-- gauges a product's potential to substitute another comparable product effectively. -->

No requirements for replaceability.

---
