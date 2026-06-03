# Project Center Demo

**Project Center Demo** is a demonstration repository for the Project Center concept: a lightweight project workspace based on Microsoft 365 and Power Platform for small and medium project-driven companies.

The goal of this repository is to show how project documentation can be structured, presented, and supported with clear Markdown content and Mermaid diagrams.

---

# Project Center Concept

## 1. Purpose

Project Center is a concept for a lightweight, managed project workspace based on Microsoft 365 and Power Platform.

Many companies already use Microsoft 365, Teams, SharePoint, Outlook, and Excel, but project information is often scattered. Documents are stored in one place, email communication in another, meetings and tasks are handled separately, and the history of decisions is often lost.

Project Center connects this information around one central object: the project.

A project becomes not just a database record, but a working interface where the user can see the client, contacts, documents, events, automation, and next actions.

## 2. Core Problem

Small and medium project-driven companies often already have digital tools, but they do not have one central project workspace.

A typical situation:

- documents are stored in SharePoint;
- emails are handled in Outlook;
- discussions happen in Teams;
- some data is maintained in Excel;
- tasks are managed separately;
- the project history is not collected in one place.

As a result, it is difficult for an employee to quickly answer simple questions:

- what is currently happening in the project;
- where the project documents are stored;
- who the client and contact person are;
- which decisions have already been made;
- what actions should be completed next.

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "background": "#ffffff",
    "primaryColor": "#EEEAFD",
    "primaryBorderColor": "#8B5CF6",
    "primaryTextColor": "#111827",
    "lineColor": "#8B5CF6",
    "secondaryColor": "#FFF7B2",
    "tertiaryColor": "#DDF7EA"
  }
}}%%
flowchart LR
    EX[Excel]:::old
    OUT[Outlook]:::old
    TEAMS[Teams]:::old
    SP[SharePoint]:::old
    FILES[Files]:::old

    PC[Project Center]:::core

    EX -. project lists .-> PC
    OUT -. emails .-> PC
    TEAMS -. discussions .-> PC
    SP -. documents .-> PC
    FILES -. attachments .-> PC

    classDef core fill:#EEEAFD,stroke:#8B5CF6,color:#111827,stroke-width:1.5px;
    classDef old fill:#FFF1DD,stroke:#E5A85A,color:#111827,stroke-width:1px;
```

## 3. Solution Idea

Project Center does not replace Microsoft 365. It uses Microsoft 365 as the foundation and adds a managed layer for project work.

The company continues to work in a familiar environment:

- Microsoft 365;
- Teams;
- SharePoint;
- Outlook;
- Power Platform.

At the center is the project interface. It connects the client, contacts, documents, project history, automation, and future scenarios.

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "background": "#ffffff",
    "primaryColor": "#EEEAFD",
    "primaryBorderColor": "#8B5CF6",
    "primaryTextColor": "#111827",
    "lineColor": "#8B5CF6",
    "secondaryColor": "#FFF7B2",
    "tertiaryColor": "#DDF7EA"
  }
}}%%
flowchart TB
    P[Project Interface]:::core

    C[Client Company]:::soft
    K[Contact Person]:::soft
    D[Documents Folder]:::doc
    H[Project History]:::soft
    A[Automation]:::auto
    N[Teams Notification]:::auto

    P --> C
    P --> K
    P --> D
    P --> H
    P --> A
    A --> N

    classDef core fill:#EEEAFD,stroke:#8B5CF6,color:#111827,stroke-width:1.5px;
    classDef soft fill:#EAF7EE,stroke:#7BC99A,color:#111827,stroke-width:1px;
    classDef doc fill:#FFF1DD,stroke:#E5A85A,color:#111827,stroke-width:1px;
    classDef auto fill:#F3E8FF,stroke:#A855F7,color:#111827,stroke-width:1px;
```

## 4. Value for the Client

Project Center gives the client a clear working center on top of the Microsoft environment they already use. It is not a large and complex system that has to replace everything at once.

Core value:

- less time spent searching for information;
- a clear project history;
- documents connected to the right project;
- the team can see the current project state;
- new processes can be added step by step;
- the company does not need to start with a large and expensive system implementation.

This is especially useful for small project-driven companies that do not have a dedicated internal IT team but regularly work with projects, clients, documents, meetings, and deadlines.

## 5. Core Solution Model

The core of Project Center consists of a small set of entities and relationships.

Minimum structure:

- project;
- company;
- contact;
- responsible person;
- project documents;
- project history;
- automation.

This core can be quickly adapted for different types of businesses: architecture, engineering, installation services, solar installations, manufacturing, technical services, or other project-based services.

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "background": "#ffffff",
    "primaryColor": "#EEEAFD",
    "primaryBorderColor": "#8B5CF6",
    "primaryTextColor": "#111827",
    "lineColor": "#8B5CF6",
    "secondaryColor": "#FFF7B2",
    "tertiaryColor": "#DDF7EA"
  }
}}%%
flowchart LR
    COMPANY[Company]:::soft
    CONTACT[Contact]:::soft
    USER[Responsible Person]:::soft
    PROJECT[Project]:::core
    DOCS[Documents]:::doc
    HISTORY[History]:::soft
    FLOW[Automation]:::auto

    COMPANY --> PROJECT
    CONTACT --> PROJECT
    USER --> PROJECT
    PROJECT --> DOCS
    PROJECT --> HISTORY
    PROJECT --> FLOW

    classDef core fill:#EEEAFD,stroke:#8B5CF6,color:#111827,stroke-width:1.5px;
    classDef soft fill:#EAF7EE,stroke:#7BC99A,color:#111827,stroke-width:1px;
    classDef doc fill:#FFF1DD,stroke:#E5A85A,color:#111827,stroke-width:1px;
    classDef auto fill:#F3E8FF,stroke:#A855F7,color:#111827,stroke-width:1px;
```

## 6. Example Working Scenario

One of the key Project Center scenarios is automatic project folder creation.

The user creates a project and saves it. After that, the system creates a project folder in SharePoint, generates the folder name from the project number and project name, saves the folder link in the project interface, and sends a notification to Teams.

This gives every project its own working space for documents immediately after creation.

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "background": "#ffffff",
    "primaryColor": "#EEEAFD",
    "primaryBorderColor": "#8B5CF6",
    "primaryTextColor": "#111827",
    "actorBkg": "#EEEAFD",
    "actorBorder": "#8B5CF6",
    "actorTextColor": "#111827",
    "actorLineColor": "#8B5CF6",
    "signalColor": "#111827",
    "signalTextColor": "#111827",
    "noteBkgColor": "#FFF7B2",
    "noteBorderColor": "#D6B800",
    "noteTextColor": "#111827",
    "sequenceNumberColor": "#ffffff"
  }
}}%%
sequenceDiagram
    autonumber

    participant U as User
    participant APP as Project Center App
    participant DV as Dataverse
    participant SP as SharePoint
    participant FL as Power Automate
    participant TM as Teams

    rect rgb(240, 240, 240)
    Note over U, APP: Create Project
    U->>APP: Enter project data
    APP->>DV: Save project record
    end

    rect rgb(220, 240, 220)
    Note over DV, FL: Trigger Automation
    DV->>FL: Project created event
    FL->>DV: Read project number and name
    end

    rect rgb(200, 220, 255)
    Note over FL, SP: Project Folder
    FL->>SP: Create project folder
    SP-->>FL: Return folder link
    end

    rect rgb(255, 240, 220)
    Note over FL, DV: Link Folder
    FL->>DV: Save folder link in project record
    end

    rect rgb(240, 220, 255)
    Note over FL, TM: Team Notification
    FL->>TM: Send project notification
    end

    rect rgb(220, 255, 240)
    Note over APP, U: Result
    APP-->>U: Project is ready with linked document folder
    end
```

## 7. Step-by-Step Development

Project Center can be implemented gradually.

First, the basic project center is created. Then document management is connected. After that, simple automation, additional business processes, and AI scenarios can be added.

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "background": "#ffffff",
    "primaryColor": "#EEEAFD",
    "primaryBorderColor": "#8B5CF6",
    "primaryTextColor": "#111827",
    "lineColor": "#8B5CF6"
  }
}}%%
flowchart LR
    A[Project Center Core]:::core
    B[Document Management]:::doc
    C[Teams Notifications]:::auto
    D[Business Processes]:::soft
    E[AI Agent Scenarios]:::ai

    A --> B --> C --> D --> E

    classDef core fill:#EEEAFD,stroke:#8B5CF6,color:#111827,stroke-width:1.5px;
    classDef doc fill:#FFF1DD,stroke:#E5A85A,color:#111827,stroke-width:1px;
    classDef auto fill:#F3E8FF,stroke:#A855F7,color:#111827,stroke-width:1px;
    classDef soft fill:#EAF7EE,stroke:#7BC99A,color:#111827,stroke-width:1px;
    classDef ai fill:#DDEBFF,stroke:#5B8DEF,color:#111827,stroke-width:1px;
```

## 8. Suitable Use Cases

Project Center is suitable for companies whose work is organized around projects, clients, documents, and communication.

Examples:

- architecture studios;
- engineering companies;
- installation companies;
- solar installation companies;
- service companies;
- small manufacturing and technical companies.

The common pattern is simple: these companies already use Microsoft 365, but they do not have one central project workspace.

## 9. What the Demo Shows

The Project Center demo shows the approach, not a finished product.

Main demo idea:

- create a project;
- connect it with a client and contacts;
- show project fields;
- create or open the document folder;
- show a Teams notification;
- explain how the solution can evolve further.

This demonstration shows how Microsoft 365 and Power Platform can be used to quickly build a clear information system foundation for a project-driven company.

## 10. Summary

Project Center is a way to turn existing Microsoft 365 tools into a managed project environment.

It helps the company stop searching for information in different places and start working through one project center: project, client, contacts, documents, history, and automation.

The main value of the concept is a fast start, clear structure, and gradual development without replacing the company’s entire digital environment.
