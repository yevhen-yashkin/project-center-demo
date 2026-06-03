# Project Center Demo

**Project Center Demo** is a demonstration repository for the Project Center concept: a lightweight project workspace based on Microsoft 365 and Power Platform for small and medium project-driven companies.

The goal of this repository is to show how project documentation can be structured, presented, and supported with clear Markdown content and Mermaid diagrams.

---

# Project Center Concept

## 1. Назначение

Project Center — это концепт небольшого управляемого центра проектной работы на базе Microsoft 365 и Power Platform.

Многие компании уже используют Microsoft 365, Teams, SharePoint, Outlook и Excel, но проектная информация часто остаётся разрозненной. Документы лежат в одном месте, переписка — в другом, встречи — отдельно, задачи — отдельно, а история решений теряется.

Project Center связывает эту информацию вокруг одного центрального объекта — проекта.

Проект становится не просто записью в таблице, а рабочим центром, через который можно видеть клиента, контакты, документы, события, автоматизацию и дальнейшие действия.

## 2. Основная проблема

У малых и средних проектных компаний часто уже есть цифровые инструменты, но нет единого проектного центра.

Типичная ситуация:

- документы хранятся в SharePoint;
- переписка идёт через Outlook;
- обсуждения проходят в Teams;
- часть данных ведётся в Excel;
- задачи фиксируются отдельно;
- история проекта не собрана в одном месте.

В результате сотруднику сложно быстро ответить на простые вопросы:

- что сейчас происходит по проекту;
- где лежат документы;
- кто клиент и контактное лицо;
- какие решения уже были приняты;
- какие действия нужно выполнить дальше.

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

## 3. Идея решения

Project Center не заменяет Microsoft 365. Он использует Microsoft 365 как основу и добавляет управляемый слой для проектной работы.

Компания продолжает работать в знакомой среде:

- Microsoft 365;
- Teams;
- SharePoint;
- Outlook;
- Power Platform.

В центре находится интерфейс проекта. С ним связываются клиент, контакты, документы, история действий, автоматизация и дальнейшие сценарии.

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

## 4. Ценность для клиента

Project Center даёт клиенту не новую сложную систему, а понятный рабочий центр поверх уже используемой среды Microsoft.

Основная ценность:

- меньше поиска информации;
- понятная история проекта;
- документы связаны с конкретным проектом;
- команда видит актуальное состояние;
- новые процессы можно подключать постепенно;
- не нужно сразу внедрять большую дорогую систему.

Это особенно важно для небольших проектных компаний, где нет отдельной внутренней IT-команды, но есть регулярные проекты, клиенты, документы, встречи и сроки.

## 5. Базовое ядро решения

Базовое ядро Project Center состоит из небольшого набора сущностей и связей.

Минимальный состав:

- проект;
- компания;
- контакт;
- пользователь / ответственный;
- документы проекта;
- история действий;
- автоматизация.

Это ядро можно быстро адаптировать под разные виды бизнеса: архитектура, инженерия, монтаж, сервисные работы, солнечные установки, производство или другие проектные услуги.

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

## 6. Пример рабочего сценария

Один из ключевых сценариев Project Center — автоматическое создание проектной папки.

Пользователь создаёт проект и нажимает сохранение. После этого система создаёт папку проекта в SharePoint, формирует имя папки по номеру и названию проекта, сохраняет ссылку в интерфейсе проекта и отправляет уведомление в Teams.

Так проект сразу получает своё рабочее место для документов.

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

## 7. Поэтапное развитие

Project Center можно внедрять постепенно.

Сначала создаётся базовый центр проекта. Затем подключается управление документами, потом простая автоматизация, затем дополнительные процессы и AI-сценарии.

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

## 8. Для кого подходит

Project Center подходит компаниям, у которых работа строится вокруг проектов, клиентов, документов и коммуникации.

Примеры:

- архитектурные бюро;
- инженерные компании;
- монтажные компании;
- компании по солнечным установкам;
- сервисные компании;
- небольшие производственные и технические компании.

Общий признак таких компаний: у них уже есть Microsoft 365, но нет единого проектного центра.

## 9. Что показывает демонстрация

Демонстрация Project Center показывает подход, а не финальный продукт.

Главная идея демонстрации:

- создать проект;
- связать его с клиентом и контактами;
- показать проектные поля;
- создать или открыть папку документов;
- показать уведомление в Teams;
- объяснить, как это может развиваться дальше.

Такой демонстрационный контур показывает, что из Microsoft 365 и Power Platform можно быстро собрать понятную основу информационной системы для проектной компании.

## 10. Итог

Project Center — это способ превратить уже имеющиеся инструменты Microsoft 365 в управляемую проектную среду.

Он помогает компании не искать информацию по разным местам, а работать через единый проектный центр: проект, клиент, контакты, документы, история и автоматизация.

Главная ценность концепта — быстрый старт, понятная структура и возможность постепенного развития без резкой замены всей цифровой среды компании.
