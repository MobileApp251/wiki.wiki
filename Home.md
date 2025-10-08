# 1. Project Overview

- Project Name: **CloneJira**
- Slogan: "No deadlines missed" - "Không deadline nào bị bỏ lại phía sau"
- Purpose: This mobile application aims to manage projects and assignments by enabling teams to plan, track, and collaborate on tasks. The goal is to improve productivity, enhance communication, provide clear visibility into project progress through an intuitive and accessible mobile platform, and also decrease the ratio of missing deadlines.

# 2. Market Research

### Existing Project Management Applications

Below are five similar project management applications currently available on the market:

| **Application** | **Key Features** | **Notes** |
|------------------|------------------|-----------|
| **Trello** | - Based on the **Kanban** method, allowing users to create boards to organize work.<br>- Each board contains multiple lists and cards to manage tasks.<br>- Supports **drag-and-drop** to track progress.<br>- Integrates **comments**, **file attachments**, and **checklists**. | - User-friendly and intuitive.<br>- Lacks strong notification features — users must track deadlines manually.<br>- Not ideal for complex, multi-step projects. |
| **Asana** | - Provides tools to **assign tasks** to team members.<br>- Supports **due dates** and multiple views (list, board, calendar).<br>- Sends **notifications** and **reminders** for upcoming deadlines.<br>- Generates **performance reports**. | - Great for large teams and complex projects.<br>- May feel overwhelming for students due to too many features.<br>- Steeper learning curve for new users. |
| **ClickUp** | - Offers multiple views: **List**, **Kanban**, **Gantt**, and **Dashboard**.<br>- Highly customizable: **fields**, **templates**, and **workflows**.<br>- Includes **task assignment**, **time tracking**, and **reporting**.<br>- Integrates with **Slack**, **Google Drive**, and **Zoom**. | - Powerful but can be confusing for new users.<br>- Too complex for simple coursework management. |
| **Microsoft To Do** | - Create **personal task lists** and set **reminders**.<br>- Supports **list sharing** for collaboration.<br>- Integrates with **Microsoft 365** and **Outlook**. | - Lacks advanced project management features.<br>- Focused on **personal tasks**, not group projects. |
| **Notion** | - Combines **task management**, **note-taking**, **tables**, and **databases**.<br>- Allows **custom pages** with blocks (text, image, list, table).<br>- Supports **sharing** and **real-time collaboration**. | - Highly flexible but hard for beginners.<br>- Requires time to learn, not ideal for quick student use. |

### Observations and Opportunities

- **Lack of Notification Features:** Many current apps do not provide automatic deadline alerts, causing students to miss submission dates.  
- **Unnecessary Complexity:** Platforms like **Asana** and **ClickUp** offer too many features that students rarely need.  
- **Lack of Student Focus:** Most existing apps are designed for business teams, not for student project management needs.  

### Our Solution

Our project management application for student coursework addresses these issues by:

- Providing **automatic deadline notifications** to prevent missed submissions.  
- Offering a **simple, intuitive interface** focused on essential student needs.  
- Integrating **review and feedback** features to strengthen team collaboration.  

With these improvements, our app provides a **simple, effective, and student-friendly** solution for managing large coursework projects.


# 3. Business Canvas

![BMC Diagram](https://drive.google.com/uc?id=17LOzmYDKaqZWk_mr3rKQy_BMU8KcuPTs)
<p align="center">
  <em>Picture: Bussiness Model Canvas</em>
</p>
Business Model Canvas illustrates the operational model of the Clone Jira application — a platform that helps students manage academic projects effectively, track deadlines and collaborate with teammates in a visual and convenient way.

# 4. MVP Features

### Overview
To ensure the CloneJira mobile app launches with meaningful value for users, our team has identified two core MVP features:
- Project Management
- Deadline Notification
These two feature capture the essence of a work management tool and provide users with a complete basic workflow from day one.

### MVP Feature Details
| **Feature** | **Description** | **Key Functions** | **User Value** | **Technical Considerations** |
|--------------|-----------------|-------------------|----------------|------------------------------|
| **Project Management** | Enables users to create, edit, and track projects and related tasks. | - Create new projects with name, description, and timeline.<br> - Add and assign tasks with priority and status (To Do / In Progress / In Reviewing / Done / Reject).<br> - View overall progress in Kanban or List view. | - Core structure of the system.<br> - Helps users organize and visualize work clearly.<br> - Fundamental for Jira-like functionality. | - Requires data modeling for projects, tasks, and statuses.<br> - UI/UX for Kanban and list views.<br> - Backend API integration for synchronization. |
| **Deadline Notification** | Sends reminders before task or project deadlines. | - Customizable reminder time (e.g., 1 hour, 1 day, 3 days before due).<br> - Push notifications on mobile devices.<br> - Manage preferences in settings. | - Prevents missed deadlines.<br> - Personalizes experience and boosts productivity.<br> - Increases engagement via proactive alerts. | - Implement time-based triggers.<br> - Integrate with mobile notification APIs.<br> - Store user preferences for flexible reminders. |

### Impact–Effort Matrix
![Impact Effort Matrix](https://drive.google.com/uc?export=view&id=1m9upMokV-MXN2Hk5GUT9TeXUJjtJ-qYY)
<p align="center">
  <em>Picture: Impact Effort Matrix</em>
</p>

Project Management is placed in the High Impact – High Effort quadrant. This feature is the core functionality of the CloneJira Application, allow user to create, assign, track projects and tasks. It delivers high value because it is the main action of user to interact with the system. However, building this feature requires effort on design, backend logic, database management and complecxity UX/UI. Beacause of these reasons, Project Management feature is High Impact – High Effort.

Deadline Notification is placed in the High Impact – Low Effort quadrant. This feature provides automatic reminders or push notifications to alerts users about upcoming deadlines. It may be simple to implement but it improves user engagement and task completion rates.

Together, these two features balance core functionality and user experience: the Project Management module builds the backbone of the application, while the Deadline Notification feature ensures users remain active and productive within it.

# 5. User Flows

![User flow diagam](https://drive.google.com/uc?export=view&id=124oK07BiGl2UBP4BCc9dlDaH_-wTExzH)
<p align="center">
  <em>Picture: User flow diagam</em>
</p>

The below User Flow Diagram illustrates the flows of MVP Features of team's system: Project Management & Collaboration, Deadline Settings & Notification.

[Next Section →](https://github.com/MobileApp251/wiki/wiki/Planning)