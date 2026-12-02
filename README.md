# SOFTWARE CONFIGURATION MANAGEMENT PLAN
## ONLINE EXAMINATION MANAGEMENT SYSTEM (OEMS)
### Group D

**Version:** 1.0

---

# 1. INTRODUCTION

## 1.1 Introduction

The Online Examination Management System (OEMS) is a web-based application designed to help educational institutions create, schedule and conduct examinations online. The system allows lecturers to create examination questions, manage assessments and view students' results, while students can securely access examinations, submit their answers and view their results where permitted.

This Software Configuration Management Plan (SCMP) establishes the procedures and guidelines for identifying, controlling, tracking and managing changes to the software components and documentation throughout the development of the OEMS. It provides a structured approach to managing project versions, reviewing modifications and ensuring that approved changes are properly tested before being incorporated into the system.

## 1.2 Purpose of the SCMP

The purpose of this plan is to ensure that all software components and project documents are properly managed throughout the development lifecycle. It defines how configuration items will be identified, how changes will be controlled, how different versions will be maintained and how completed changes will be reviewed and approved.

The plan also provides a common framework that enables team members to collaborate effectively while reducing errors, unauthorised modifications and inconsistencies in the project.

## 1.3 Scope

This plan applies to the development and maintenance activities of the Online Examination Management System. It covers the management of source code, database scripts, requirements documents, test cases, technical documentation and configuration files.

It also addresses version control, change management, testing, release management, configuration audits, backup procedures and the use of supporting development tools.

## 1.4 SCM Objectives

The main objectives of software configuration management for the OEMS project are to:

1. Maintain consistent and identifiable versions of all project components.
2. Prevent unauthorised modifications to source code and other configuration items.
3. Track changes and development activities throughout the project.
4. Establish a controlled process for requesting, reviewing and approving changes.
5. Ensure that software modifications are tested before they are released.
6. Improve collaboration and coordination among project team members.
7. Maintain accurate project records and documentation.
8. Ensure that approved software versions can be identified and recovered when necessary.

---

# 2. SCM MANAGEMENT

## 2.1 Purpose and Scope

This section defines who is responsible for configuration management on the OEMS project, what authority each role holds, and how SCM activities are coordinated day to day. It applies to every team member and to all configuration items, including source code, database scripts, requirements, test cases, documentation and configuration files.

## 2.2 SCM Team Structure

The team uses a lightweight structure. The Project/SCM Lead is accountable for configuration management, a Change Control Board (CCB) decides on significant changes, and the rest of the team carries out day-to-day SCM work.

- Project/SCM Lead (chairs the Change Control Board).
- Change Control Board (CCB): SCM Lead (chair), Security Lead, Tester and Developer representative.
- Developers.
- Release/Build Manager.
- Tester (QA).
- Security Lead.
- Configuration Auditor (assigned per release and independent of the SCM Lead).

**Governing principles:**

- One person may hold more than one role in a small team, but no one can approve their own change.
- The Configuration Auditor is not the SCM Lead, so audits remain independent.
- Changes affecting authentication, role-based access, input validation or secrets require Security Lead review.

## 2.3 Roles and Responsibilities

**Project/SCM Lead**
- Owns and maintains the SCMP.
- Assigns SCM tasks.
- Maintains Jira workflow and board.
- Chairs the CCB.
- Triages change requests.
- Approves baselines and releases.
- Resolves conflicts.

**Developers**
- Work on Jira-linked branches.
- Make traceable commits.
- Open and review pull requests.
- Resolve merge conflicts.
- Update affected documents and database scripts.
- Fix defects.

**Release/Build Manager**
- Maintains build pipelines and branch protection.
- Creates version tags and release notes.
- Deploys approved releases.
- Runs and checks backups.

**Tester**
- Maintains test cases.
- Runs Jest, Cypress and Postman tests.
- Logs defects in Jira.
- Verifies fixes.
- Signs off test results.

**Security Lead**
- Reviews security-related changes.
- Checks that secrets are not stored in the repository.
- Scans dependencies and reviews supplier risk.

**Configuration Auditor**
- Checks approved Jira changes against merged pull requests and tags.
- Verifies released versions against documentation.
- Records audit findings in Jira.

## 2.4 Change Control Board (CCB)

The CCB reviews proposed changes, their impact and their risk before development starts.

Its members are the SCM Lead (chair), Security Lead, Tester and one Developer representative.

- **Quorum:** Three members, including the chair.
- **Decision rule:** Majority vote, with the chair holding the casting vote.
- **Responsibilities:** Reviews major changes, baseline changes and disputed or failed reviews.
- **Meetings:** Weekly meetings of approximately 20 minutes, with emergency meetings held as needed.
- **Records:** Every decision is recorded on the relevant Jira issue.

## 2.5 Configuration Item Ownership

| Configuration Item | Owner |
|---|---|
| Source code (React frontend and NestJS backend) | Developers, with one named owner per module |
| Database scripts and migrations | Backend Developer |
| Configuration files and CI/CD workflows | Release/Build Manager |
| Requirements and SCM documents | SCM Lead |
| Test cases and test reports | Tester |
| Security reports | Security Lead |
| Release notes and release records | Release/Build Manager |

## 2.6 Coordination

Jira is the single source of truth for changes, defects and decisions. GitHub holds the code and its history. Chat is used for quick coordination only; decisions made in chat are copied to the relevant Jira issue.

Weekly SCM/CCB meetings review new change requests, blocked items and upcoming releases. Pre-release audits and go/no-go checks take place before every release.

---

# 3. SCM ACTIVITIES

## 3.1 Configuration Identification

Configuration identification is the process of identifying and defining the software components, documents and other project items that must be controlled throughout OEMS development. Each configuration item (CI) is assigned a unique identifier, description, version number and owner where applicable.

The following items are identified as configuration items:

- Software requirements and system specifications.
- System design documents and architecture diagrams.
- Source code files and application modules.
- Database schemas and scripts.
- Test plans, test cases and test reports.
- Configuration files and deployment documentation.
- The Software Configuration Management Plan (SCMP).

The following naming convention is used for configuration items:

- OEMS-REQ-001 – Requirements document.
- OEMS-DES-001 – System design document.
- OEMS-SRC-001 – Source code component.
- OEMS-TST-001 – Testing documentation.
- OEMS-SCMP-001 – Configuration management plan.

## 3.2 Version Control

Git and GitHub are used to manage and track changes to OEMS project files. Git maintains the history of changes, while GitHub provides a shared repository for collaboration and storage of project deliverables. Team members work on assigned branches rather than making changes directly to the main branch.

Each change is committed with a meaningful commit message containing the relevant Jira task key. Changes are submitted through pull requests and reviewed by at least one other team member before being merged into main. The Jira key links each issue, branch, commit, pull request and release.

The project uses Major.Minor.Patch version numbering:

- **Major:** Indicates significant system changes.
- **Minor:** Indicates new features or sections.
- **Patch:** Indicates minor corrections, bug fixes or updates.

Approved versions are used as configuration baselines at milestones such as requirements approval, design approval, testing completion and final release. Changes to an approved baseline must be documented, reviewed and approved.

## 3.3 Change Management

Any team member can request a change, such as a bug fix, new feature or documentation update. Each request is recorded as a Jira ticket containing a title, description, reason, affected OEMS component, priority and assignee.

The assignee creates a Jira-linked branch, commits changes using the Jira key, and opens a pull request into main when the work is ready. Another group member reviews the changes for correctness, consistency and clarity.

The main branch is protected. At least one team member other than the author must approve the pull request, and review comments must be addressed. Nobody may push directly to main or approve their own work.

## 3.4 Testing

Changes are tested before merging to ensure that faults do not reach main. OEMS testing covers:

- **Functional testing:** The changed feature works as described in the Jira ticket.
- **Regression testing:** Related features such as login, starting an examination, submitting answers and viewing results continue to work.
- **Data checks:** Examination submissions and grades are saved correctly and are not lost or duplicated.
- **Documentation checks:** Documentation changes are accurate and consistent with the SCMP.

If a test fails, the ticket remains In Progress. The fix is committed to the same branch and the pull request is updated for re-review.

## 3.5 Release Management

1. The approved pull request is merged into main.
2. The merge is recorded in GitHub history, linking the Jira key, commit, review and approver.
3. Releases are assigned a version number (for example, v1.1.0) as a Git tag, and the change is recorded in release notes or a changelog.
4. The Jira ticket is moved to Done only after the pull request has been merged.

## 3.6 Configuration Audits and Backup

Before each release, the Configuration Auditor checks that approved Jira changes match merged pull requests and release tags, and that the released version matches its documentation. Audit findings are recorded in Jira and must be addressed before release.

The Release/Build Manager runs and checks backups. Backup and recovery records are maintained according to the project or school policy.

## 3.7 Change Categories

**Minor changes:** Typos, user-interface text and documentation fixes. These require peer review by another developer, with the SCM Lead informed.

**Major changes:** Database schema changes, authentication or role-based access changes, API contracts, new dependencies and new features. These require CCB approval before development starts.

**Emergency changes:** Production-breaking defects or security vulnerabilities. The SCM Lead and Security Lead approve immediately, and the CCB reviews the decision at its next meeting.

---

# 4. TOOLS, TECHNIQUES AND ENVIRONMENT

## 4.1 SCM Tools

Git and GitHub are used for source code management and version control. GitHub supports separate branches, change history, collaboration and pull requests before changes are merged into main.

Jira is used to assign tasks, monitor progress, track issues and coordinate project activities. Each task has a unique identifier that links work in GitHub to its corresponding Jira task.

Microsoft Word is used to prepare and maintain the SCMP and other project documentation.

Supporting development and testing tools include:

- Visual Studio Code.
- React.
- Node.js/NestJS.
- PostgreSQL.
- Postman.
- Jest.
- Cypress.
- GitHub Actions.

## 4.2 Techniques

- **Branch-based development:** Team members work on task-specific branches rather than directly on main.
- **Commit traceability:** Commit messages include the relevant Jira task key.
- **Peer review:** Changes are submitted through pull requests and reviewed before merging.
- **Version numbering:** Major.Minor.Patch is used to identify approved software versions.
- **Configuration baselines:** Approved versions are established at important project milestones.
- **Automated and manual testing:** Changes are checked before release.

## 4.3 Development and Operating Environment

The project uses separate development, testing/staging and production environments.

- **Development:** Used for implementation and initial checks.
- **Testing/Staging:** Used to verify changes before release.
- **Production:** The live environment for the operational OEMS.

Changes are promoted to production only after the required review, testing and approval.

The project uses React for the frontend, Node.js/NestJS for backend development and PostgreSQL for database management. Postman, Jest and Cypress support API, unit and end-to-end testing. GitHub Actions may be used to automate build and test checks.

---

# 5. SUPPLIER/SUBCONTRACTOR CONTROL

The OEMS project may depend on external software libraries, frameworks, tools, hosting services and other third-party resources. The project team ensures that these resources are suitable, reliable, secure and compatible with the system.

Before introducing an external component, the team assesses its purpose, compatibility, licensing requirements, security risks, maintenance status and reliability. Only approved components are incorporated into the project.

The team documents important third-party dependencies and monitors them for updates, security vulnerabilities or changes that could affect the system. Any change to an approved external component follows the project's change management procedures.

The Security Lead reviews dependency vulnerabilities and supplier risks. Where a supplier or subcontractor provides a service or component, the team considers its reliability, security, compatibility, licensing and ongoing maintenance before approval.

---

# 6. RECORDS, COLLECTION AND RETENTION

## 6.1 Records to be Collected

Project records are maintained to support traceability, accountability, verification and future maintenance of the OEMS.

Records include:

- The SCMP and other project documentation.
- Requirements documents and system specifications.
- Source code, Git history, commits and pull requests.
- Jira tasks, defects, change requests and project decisions.
- Code review approvals and testing reports.
- Security reports, release records and version information.
- Backup records and audit findings.

## 6.2 Collection and Storage

GitHub serves as the primary repository for source code and version-controlled project files. Jira maintains task, issue and change-tracking records.

Final project documents and approved deliverables are stored in the designated project storage location. Important decisions made through chat are copied to the relevant Jira issue.

## 6.3 Retention Periods

Project records are retained throughout the project lifecycle and after completion for future reference, maintenance, auditing and academic assessment.

The following retention periods apply:

| Record | Retention Period |
|---|---|
| Source code, Git history, requirements and SCM documentation | Throughout the project and for two years after completion |
| Change requests and Jira issue records | Two years after project completion |
| Test reports and security reports | Two years after project completion |
| Release records | Two years after project completion |
| Database backups | According to the school's or project's backup and retention policy |

Access to project records is restricted to authorised team members. Important records are protected against unauthorised modification or loss.

---

**END OF SOFTWARE CONFIGURATION MANAGEMENT PLAN**
