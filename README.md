# CampusConnectFeedback
# SYSTEM IMPLEMENTATION SUMMARY

The CAMPUS CONNECT system was implemented using C# Windows Forms as its primary application interface. It was designed to provide an organized platform for managing JS Prom event information, attendee records, registration transactions, and feedback submissions at STI College Caloocan Campus.

The application consists of five major modules: Event Information Management, Attendee Management, Registration Management, Feedback Management, and Dashboard and Summary. These modules work together to support the different activities involved in organizing and monitoring school events.

For database management, Microsoft SQL Server was used to store event information, attendee records, and registration transactions through the `Events`, `Attendees`, and `Registrations` tables. MongoDB was used to store attendee feedback through the `feedback` collection. ADO.NET and MongoDB.Driver were used to establish communication between the application and the respective databases.

The application also follows a repository-based structure to separate database operations from the Windows Forms interface. This organization allows the system's forms, application logic, and database operations to be maintained independently.

Overall, the implementation focused on integrating the system's major modules into one application and providing an organized process for managing JS Prom event-related information.

# FUNCTIONAL TEST SUMMARY

Functional testing was conducted to determine whether the major features of CAMPUS CONNECT performed according to their intended requirements. The testing covered login authentication, dashboard display, event management, attendee management, registration processing, registration records, feedback submission, and database integration.

A total of 25 sample test cases were prepared and executed. Out of these, 22 test cases passed, 3 failed during initial testing, and 0 remained unexecuted. The failed test cases involved invalid login handling, incomplete registration input, and feedback retrieval. These issues were documented and addressed through application validation and database operation corrections.

After the necessary corrections, the affected functions were retested to verify their expected behavior.

**Sample Functional Test Results:**

| Testing Result | Number of Test Cases |
|---|---:|
| Total test cases | 25 |
| Passed | 22 |
| Failed (initial testing) | 3 |
| Not Executed | 0 |

The sample results indicate that the majority of the tested functions performed according to their expected behavior. The identified errors also provided the proponents with areas for improvement before final system deployment.

# USER EVALUATION SUMMARY

A sample user evaluation was conducted to assess the usability and functionality of CAMPUS CONNECT from the perspective of its intended users. The evaluation was designed to gather feedback regarding the system's interface, ease of navigation, accessibility of event information, registration process, and feedback submission features.

The proponents used a structured evaluation questionnaire containing statements rated through a five-point Likert scale, ranging from 1 (Strongly Disagree) to 5 (Strongly Agree). The questionnaire was intended for selected students and event organizers who represent the potential users of the application.

For the sample evaluation procedure, the proponents planned to invite 30 respondents consisting of 25 students and 5 event organizers from STI College Caloocan Campus. The questionnaire was to be distributed after the respondents had the opportunity to interact with the system. Responses would then be organized and analyzed using frequency counts, percentages, and weighted mean, if required by the research adviser.

The evaluation was intended to measure the respondents' perceptions of the system's usability, functionality, reliability, and overall satisfaction. The findings would serve as a basis for identifying possible improvements to the application.

The actual respondent count, questionnaire distribution date, collected responses, and computed evaluation results must be supplied after the evaluation has been conducted. No final user satisfaction rating or weighted mean is reported in this sample.
