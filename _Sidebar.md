# 🚀 TalentMesh Wiki

---

Welcome to the official wiki for **TalentMesh**, our innovative **Interview as a Service (IaaS)** platform, codenamed **Earendel**! 🌟

Here's a guide to help you navigate our documentation:

*   **🚪 Getting Started**
    *   📄 [**TalentMesh Overview**](Link to Overview) - Learn about our revolutionary IaaS platform designed for **instant, affordable, and standardized technical assessments** [1].
    *   <0xF0><0x9F><0x94><0xB0> [**Exploring the Portals**](Link to Portals) - Get a quick glimpse of all our user-friendly dashboards [2].
        *   👨‍💼 [Interviewer Portal](Link to Interviewer Portal) - Discover **AI-assisted interview features** and seamless scheduling [1, 2].
        *   👨‍💻 [Candidate Portal](Link to Candidate Portal) - Experience **interactive assessments** and progress tracking [2].
        *   👑 [Admin Portal](Link to Admin Portal) - Utilize powerful **system control** and insightful analytics [1, 2].
        *   🏢 [HR Portal](Link to HR Portal) - Efficiently manage **recruitment** and your talent pipeline [1, 2].

*   **✨ Understanding TalentMesh Features**
    *   ⚙️ [**Core Features**](Link to Core Features) - Dive deep into the platform's key functionalities [1].
        *   🤖 [**AI-Powered Interview Engine**](Link to AI Interview Engine) - Explore **real-time code analysis**, **automated skill assessment and scoring**, and **behavioral analysis** through ML algorithms [1].
        *   💻 [**Advanced Technical Assessment**](Link to Advanced Technical Assessment) - Leverage **live coding environments** with 20+ languages and system design interview tools [1].
        *   📈 [**Enterprise Analytics**](Link to Enterprise Analytics) - Understand **comprehensive recruitment metrics** and detailed candidate performance analytics [1].

*   **🏛️ Technical Architecture**
    *   🏗️ [**Architecture Overview**](Link to Architecture Overview) - Gain insights into the robust underlying technology [3].
        *   🧩 [**Modular Monolithic Design**](Link to Modular Design) - Understand the benefits of our application's structural approach [3].
        *   🔒 [**Security & Authentication**](Link to Security) - Learn about our security measures, including **ASP.NET Core Identity**, **JWT Authentication**, and **Role-based Access Control (RBAC)** [3].
        *   📊 [**Monitoring & Logging**](Link to Monitoring) - Discover how we ensure platform stability with **Application Insights Integration** and **structured logging with Serilog** [3].

*   **<0xF0><0x9F><0x93><0x80> Database Schema**
    *   🗺️ [**Overview of Database Tables**](Link to Database Overview) - Understand the organization of data within TalentMesh [4].
        *   👤 [**Users and Roles**](Link to Users and Roles) - Explore the `users` [4, 5], `roles` [4, 5], and `seniority_levels` [4, 5] tables.
        *   💼 [**Job Management**](Link to Job Management) - Learn about the `jobs` [6, 7] table and related tables like `job_required_skills` [8, 9] and `job_required_subskills` [8, 9].
        *   🧑‍💼 [**Candidate Profiles and Applications**](Link to Candidate Applications) - Understand the `candidate_profiles` [4, 7] and `applications` [10, 11] tables.
        *   🗣️ [**Interview Process**](Link to Interview Process) - Explore the `interviewer_applications` [6, 11], `interviewer_availability` [6, 11], and `interviews` [10, 11] tables.
        *   技能 [**Skill and Assessment Data**](Link to Skills and Assessments) - Discover the `skills` [9, 10], `subskills` [9, 10], `quiz_questions` [8, 9], `quiz_attempts` [8, 12], and `interview_post_questions` [12, 13] tables.
        *   📝 [**Feedback and Notifications**](Link to Feedback and Notifications) - Understand the `interview_feedback` [13, 14] and `notifications` [13, 14] tables.
    *   🚦 [**Understanding Status Enums**](Link to Status Enums) - Learn about the different status values used throughout the platform [15].
        *   `interviewer_applications_status_enum`: **pending**, **approved**, **rejected** [14, 15]
        *   `applications_status_enum`: **applied**, **under review**, **accepted**, **rejected** [15]
        *   `interviews_status_enum`: **scheduled**, **completed**, **cancelled** [15]
        *   `quiz_questions_correct_option_enum`: **1**, **2**, **3**, **4** [8, 12, 15]
        *   `quiz_attempt_answers_selected_option_enum`: **1**, **2**, **3**, **4** [12, 13, 15]
        *   `interviewer_entry_form_status_enum`: **pending**, **approved**, **rejected** [5, 14, 15]

*   **📚 Documentation**
    *   [API Documentation](Link to API Documentation) [16]
    *   [Architecture Guide](Link to Architecture Guide) [16]
    *   [Developer Guide](Link to Developer Guide) [16]
    *   [Configuration Guide](Link to Configuration Guide) [16]

---