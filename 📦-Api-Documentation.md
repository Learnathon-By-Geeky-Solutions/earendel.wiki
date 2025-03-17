### API Design Overview
TalentMesh is designed to streamline technical recruitment with features like real-time coding, cheating detection, and instant feedback. Below is a structured API documentation, mirroring the provided example, to help developers and stakeholders understand how to interact with the platform.

#### User Management
This section covers API operations for managing users, including interviewers, candidates, and admins.

- **Add User**: Create a new user (interviewer, candidate, admin, etc.)
  - Endpoint: `POST /users`
  - Description: Adds a new user to the platform.

- **Update User**: Modify user details
  - Endpoint: `PUT /users/{id}`
  - Description: Updates the details of an existing user.

- **Delete User**: Remove a user
  - Endpoint: `DELETE /users/{id}`
  - Description: Deletes a user from the platform.

- **Get User by ID**: Retrieve details of a specific user
  - Endpoint: `GET /users/{id}`
  - Description: Fetches details of a user using their unique identifier.

- **Get All Users**: Retrieve all users (with appropriate permissions)
  - Endpoint: `GET /users`
  - Description: Fetches details of all registered users.

#### Interview Management
This section includes operations for scheduling and managing interviews, including coding sessions and feedback.

- **Schedule Interview**: Create a new interview slot
  - Endpoint: `POST /interviews`
  - Description: Schedules a new interview with specified details.

- **Update Interview**: Modify interview details or status
  - Endpoint: `PUT /interviews/{id}`
  - Description: Updates the details or status of an existing interview.

- **Cancel Interview**: Cancel a scheduled interview
  - Endpoint: `DELETE /interviews/{id}`
  - Description: Cancels a scheduled interview.

- **Start Coding Session**: Initiate a coding session within an interview
  - Endpoint: `POST /interviews/{interviewId}/coding-sessions`
  - Description: Starts a new coding environment for the specified interview.

- **End Coding Session**: End the coding session for an interview
  - Endpoint: `PUT /interviews/{interviewId}/coding-sessions/end`
  - Description: Ends the coding session for the specified interview.

- **Report Cheating Incident**: Log a cheating incident during an interview
  - Endpoint: `POST /interviews/{interviewId}/cheating-incidents`
  - Description: Records a cheating incident for the specified interview.

- **Generate Feedback Report**: Generate a feedback report for a completed interview
  - Endpoint: `POST /interviews/{interviewId}/feedback-reports`
  - Description: Creates a detailed feedback report for the specified interview.

- **Get Interview by ID**: Retrieve details of a specific interview
  - Endpoint: `GET /interviews/{id}`
  - Description: Fetches details of an interview using its unique identifier.

- **Get All Interviews**: Retrieve all interviews (with appropriate permissions)
  - Endpoint: `GET /interviews`
  - Description: Fetches details of all interviews.

#### Hiring Rubric Management
This section covers operations for managing hiring rubrics, essential for standardized evaluations.

- **Create Hiring Rubric**: Define a new hiring rubric for a role or experience level
  - Endpoint: `POST /hiring-rubrics`
  - Description: Adds a new hiring rubric to the platform.

- **Update Hiring Rubric**: Modify an existing hiring rubric
  - Endpoint: `PUT /hiring-rubrics/{id}`
  - Description: Updates the details of an existing hiring rubric.

- **Delete Hiring Rubric**: Remove a hiring rubric
  - Endpoint: `DELETE /hiring-rubrics/{id}`
  - Description: Deletes a hiring rubric from the platform.

- **Get Hiring Rubric by ID**: Retrieve details of a specific hiring rubric
  - Endpoint: `GET /hiring-rubrics/{id}`
  - Description: Fetches details of a hiring rubric using its unique identifier.

- **Get All Hiring Rubrics**: Retrieve all hiring rubrics
  - Endpoint: `GET /hiring-rubrics`
  - Description: Fetches details of all hiring rubrics.

#### Application Management
This section includes operations for managing applications from interviewers or candidates.

- **Submit Application**: Submit an application (from interviewers or candidates)
  - Endpoint: `POST /applications`
  - Description: Submits a new application to the platform.

- **Review Application**: Update the status of an application
  - Endpoint: `PUT /applications/{id}`
  - Description: Updates the status of an application (pending, approved, rejected).

- **Get Application by ID**: Retrieve details of a specific application
  - Endpoint: `GET /applications/{id}`
  - Description: Fetches details of an application using its unique identifier.

- **Get All Applications**: Retrieve all applications (with appropriate permissions)
  - Endpoint: `GET /applications`
  - Description: Fetches details of all applications.

---

### Business Logic
This section outlines the rules and constraints for API operations, ensuring proper access control and functionality.

#### User Management
- Only admins can add, update, or delete users.
- Users can update their own profile information.

#### Interview Management
- Only authorized personnel (admins, HR) can schedule and manage interviews.
- Interviewers can start and end coding sessions during their interviews.
- Cheating incidents can be reported by interviewers or system detection.
- Feedback reports are generated automatically upon interview completion or manually by admins.

#### Hiring Rubric Management
- Only admins can create, update, and delete hiring rubrics.
- Interviewers can associate specific rubrics with interviews they conduct.

#### Application Management
- Candidates and interviewers can submit applications.
- Admins review and update application statuses.

---

