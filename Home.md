# 1. Project Overview

- Project Name

- Slogan

- A short statement describing the purpose and goals of your mobile app project.

# 2.Market Research

- Research at least 5 similar products currently available in the market.

- Summarize insights and emphasize what gaps or opportunities your solution addresses.

# 3. Business Canvas

![Bussiness Canvas](https://drive.google.com/file/d/17LOzmYDKaqZWk_mr3rKQy_BMU8KcuPTs/view?usp=drive_link)
<p align="center">
  <em>Picture: Bussiness Model Canvas</em>
</p>
Business Model Canvas illustrates the operational model of the Clone Jira application — a platform that helps students manage academic projects effectively, track deadlines, and collaborate with teammates in a visual and convenient way.

# 4. MVP Features
### Overview
To ensure the CloneJira mobile app launches with meaningful value for users, our team has identified two core MVP features:
- Project Management
- Deadline Notification
These two feature capture the essence of a work management tool and provide users with a complete basic workflow from day one.

### MVP Feature Details
| **Feature** | **Description** | **Key Functions** | **User Value** | **Technical Considerations** |
|--------------|-----------------|-------------------|----------------|------------------------------|
| **Project Management** | Enables users to create, edit, and track projects and related tasks. | • Create new projects with name, description, and timeline.<br>• Add and assign tasks with priority and status (To Do / In Progress / In Reviewing / Done / Reject).<br>• View overall progress in Kanban or List view. | • Core structure of the system.<br>• Helps users organize and visualize work clearly.<br>• Fundamental for Jira-like functionality. | • Requires data modeling for projects, tasks, and statuses.<br>• UI/UX for Kanban and list views.<br>• Backend API integration for synchronization. |
| **Deadline Notification** | Sends reminders before task or project deadlines. | • Customizable reminder time (e.g., 1 hour, 1 day, 3 days before due).<br>• Push notifications on mobile devices.<br>• Manage preferences in settings. | • Prevents missed deadlines.<br>• Personalizes experience and boosts productivity.<br>• Increases engagement via proactive alerts. | • Implement time-based triggers.<br>• Integrate with mobile notification APIs.<br>• Store user preferences for flexible reminders. |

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

- Show how typical users will interact with these features step-by-step.