# Final Report

_A 200-300 word statement highlighting the functionality and major components of your system._

### **Abstract:** 
Outdated, verbose,  and overly complicated systems riddle maintenance shops and stock rooms that require accurate work and parts tracking. Asset Management Program was created to solve inefficiencies in tracking work done, parts used and ordering of replacement parts. This web application encompasses requirements for every aspect of a standard maintenance shop and stockroom while providing this solution packaged in a small, simple,  easy to use web application. 

_A description expanding on what you said in the abstract. Remember that a lot of readers will not continue reading if either your abstract or your introduction do not entice them to spend more time reading the rest of your report._

### **Introduction:** 
Efficient and accurate maintenance work order generation, inventory management, and tracking provide a company a means of reducing cost. It is possible to eliminate overhead of overly complicated maintenance work forms, increase efficiency of a slow and manually handled inventory systems, and properly track of all steps throughout the maintenance process under one central web application. Asset management program aims to solve all of these issues and provide a simple to use, dynamic web application to fit any maintenance shop’s needs. 

_This section will contain the bulk of your report. The body of the report should have subsections detailing each major component of your system. Use drawings and illustrations where appropriate to improve the readability of your report.  You will likely be utilizing some of the material from your feasibility study in this final report, though you may need to revise it to reflect the actual implementation.  Your report body should also discuss non-functional requirements such as performance, security, etc. If a deployment involving actual users was achieved, you will want to include details on that (e.g. analytics gathered, user response). Be sure to highlight your two areas of technical growth._

### **Body:** 
To handle all of the stated functionality, the project is broken into three large areas: Maintenance, Stockroom, and Administration. An additional area called Logbook is meant as a one stop location to summarize the other three areas and other than supporting generic entries really isn’t an area onto itself. Each area handles important workflows specific to a user’s specialty domain. Each of these subsections consistently track providing an accurate summary of every step of the maintenance process. The entire goal of these subsections are meant to provide each individual work group with easy to understand and uncomplicated work form with the intended goal of increasing productivity rates. Each of these subsections have a significant amount of backend logic to handle all of the redundancies that paper forms contain. 

**Maintenance:** This area is meant to serve the general maintenance worker, they are provided a simple form that allows them to create a work order containing the asset that needs repair. In addition to the asset, the form provides supervisor information and comments. This section also includes all work orders and their statuses.

**Stockroom:** This area of the application serves the general inventory (stockroom) worker and maintenance worker. The maintenance worker is only allowed privileges to request parts from the stockroom and to view the current inventory levels. The purpose of the stock room section serves the inventory worker, whose responsibilities include approving parts requests or ordering parts from suppliers. 

**Administration:** This area of the application provides full visibility of all sections of a maintenance shop. Including logbooks, proper tracking of all maintenance work and parts ordering provide a company with an extremely accurate means of tracking costs. 

_Software Engineering Code of Ethics and Professional Practice: Reflect on the 8 principles that you identified in the prospectus. For each such item, state it and then give a brief and clear comment on how your team addressed that item, or how that item influenced the team during the development of the project._

**1.01. Accept full responsibility for their own work.**
This is crucial to the team’s success. Each developer was responsible for a specific area of the application. The success of the application depended on both developers accepting the responsibility of providing a functioning and bug free work flow. 

**3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.**
This played a significant role with the team as the scope of goals set during the initial planning of the project changed due to changes in team size. This reality forced the team to think critically about realistic deliverables that would be presented each sprint. Another contributing factor was the unfamiliarity of the framework, which again, prevented the team from ambitious goal setting .

**3.11. Ensure adequate documentation, including significant problems discovered and solutions adopted, for any project on which they work.**
Documentation was handled significantly under project sprint reports in github, slack messages, and Google docs which contain project requirements.

**3.14. Maintain the integrity of data, being sensitive to outdated or flawed occurrences.**
This was an important for the team in two instances: this drove the concept of proper data modeling, and the necessity for proper program structure. Unfortunately these concepts were learned after the completion of the project.

**5.01 Ensure good management for any project on which they work, including effective procedures for promotion of quality and reduction of risk.**
Good management was an acquired skill devolved over each sprint. As the team encountered problems, we were able to better asses the development time requirements for implementing new features in future sprints.

**5.04. Assign work only after taking into account appropriate contributions of education and experience tempered with a desire to further that education and experience.**
The team split the work fairly, allowing each developer to get exposure to every layer of time he application, providing an evenly distributed educational experience.

**7.02. Assist colleagues in professional development.**
This was an important topic because each of the developers had different experience levels with .NET and the MVC framework. Each developer handled different levels of the application, and were able to build a their own knowledge from the strengths of other members of the team.
Each developer in the team had a varying skillset. We complimented each other by providing appropriate resources to each other ranging from framework knowledge to basic writing.

**8.01. Further their knowledge of developments in the analysis, specification, design, development, maintenance and testing of software and related documents, together with the management of the development process.**
Testing was not an emphasis during the development lifecycle of the project. This is important because as the team reflects back to the initial creation of project requirements, testing would have provided the possibility of producing a robust code base, providing an application with an emphasis on maintainability.

_Reflect on your experiences working on a team. How have you grown as professionals in your ability to work on a team? This section may have individual subsections for each team member._

### **Teamwork Reflection:** 
Overall, this team worked well together. Although this team lost a member mid-way through the semester, the remaining two members were able to adjust the workload accordingly. Both developers stepped up to the plate and provided a finished product with all of the requirements met that were initially scoped with a three member team in mind. This however, did not come without challenges, the increased workload added pressure to the developers to provide a functioning deliverable for each sprint. This added pressure caused minor pre-planning issues which grew in complexity as the project itself grew in size. Proper planning was also affected by the developers unfamiliarity of  the .NET MVC Framework. This caused issues with incorrect points values being assigned to user stories, which again, lead to inaccurate sprint planning.  Communication wasn’t generally an issue, but it did prove a challenge to get each developer on the same page so that the each area of the application had a similar user experience. 

_State here an objective assessment of lessons learned, major difficulties encountered, things you wish you had done differently, and any opportunities you see for further work to enhance and/or extend your system. What specific knowledge and/or disciplines/methodologies, etc. were key to the team’s success? E.g., scrums, project management software, frequency of meetings, a shared vision, version control, etc. What do you wish you would have known (either technical or soft skills) before tackling a project of this size and scope? In other words, how could the CS curriculum better prepare you for the capstone? What should you have pad more attention to?_

### **Conclusions:** 
In conclusion, every step of this application’s development cycle was a learning process. Developers had to understand and learn a framework that is extensively used in enterprise level software. In addition to simply learning a framework, it now had to be scaled to fit the project’s requirements, which encouraged the developers to focus and learn proper project planning. The lifecycle of each sprint was heavily supported by both developers and contributions were significant and fair. The project was implemented successfully, but there are many aspects of the project that should be implemented differently to adhere to .NET MVC’s best practices. For instance, there is no service layer in the structure of this program. This would have provided the application structure another layer of abstraction, which would have provided possibly the most important aspect in enterprise level application,  maintainability. The current state of the application would prove a challenge to maintain in the future as the project did not adhere to .NET MVC's best practices. 