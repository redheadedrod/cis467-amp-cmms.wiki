# Feasibility Study - Asset Management

By Brett Grenman. Rodney Fulk, Jason Bensel

## Technical Details

### Software Architecture
The Model-View-Controller (MVC) model provided by ASP.NET will be used to structure the web server and client. The web server will execute code and serve web pages to the client. The client is able to interact with the page, which will return information to the web server, which will perform relevant updates to the database and serve new pages to the client. 
This structure allows us to create a separation of concerns between different components, making the system both modular and easily extensible, since only relevant information will be sent to the client. 

The database server will communicate with the web server via the Entity framework, which is further described in the Frameworks subsection below. The advantage of using Entity is that it will allow us to easily build and query tables from the database without having to worry about handling the specifics of writing those interactions in SQL Server code. 

### Languages
This project will be using HTML, CSS, and Javascript with embedded C# code (executed with ASP.NET) to generate dynamic web pages. Furthermore, the frameworks described in the following section will allow users to interact with the web server, which will in turn interact with the database server via the frameworks described in the following section. 

### Frameworks
Bootstrap - The Bootstrap framework will allow us to easily create web pages that are capable of scaling to the plethora of devices that may access them. This framework is also usable on most popular web browsers, further limiting the need for us to worry about compatibility.  Finally, as a free, open-source framework, our team can take full advantage of its functionality without having to worry about licensing or financing the technology. 

Entity - This framework will allow the team to utilize the advantages of a relational database without having to worry about writing code in the SQL Server language. Instead data will be written in objects using C#, which Entity will relate to the database server via object-relational mapping. This technology is also free and open-source as part of the .NET framework. 

### User Experience Considerations
User experience (UX) considerations an important part of any software design, as it is a major factor in how end-users will realistically interact with the product. Our team will strive to iterate on the design of the web forms users will interact with in order to facilitate ease-of-use and productivity. Examples of form features that may be added include sorting and searching for work orders based on user-defined criteria, such as the date it was placed or order number. 

### Data Storage and Deployment
This system is, in the long-term, meant to be deployed on the servers of corporations that which to utilize it. For the sake of this project and our class, we will be hosting a small server off of a computer that Rodney as host to the project. We expect to deploy the the web server as well as the database server on this computer. The solution stack being used offers easy scalability to larger deployment environments, and so will not be a major focus nor concern in the scope of this project. 



## Division of Labor & Work Policies

### Developer Roles
Each team member is expected to work with the full stack of technologies being utilized for this project. Instead of dividing the work into categories such as database construction and UI development, each team member will be assigned to an end-user work role, designing functionality that will meet their needs from the system. This approach has two advantages. The first advantage is that each developer will be exposed to the full stack of technologies being used, and will gain a better understanding of the interactions between the different layers of the application. The second advantage is that each developer will become intimately familiar with their assigned work role, assuring that the needs of that group are met in the final product. The main possible drawback of this approach is possible redundancy in creation of features that overlap between the work roles, but this will be minimized by our frequent meetings and open line of communication via Slack. 

Each developer has also been assigned to a role in the team. Work roles and developer assignments are as follows:

* Rodney Fulk: 

Work role: Administration. The administrator role is responsible for verifying work orders inside the system and verifying user permissions to various information available from the database. 

Developer assignment: Project director and client. This project is Rodney’s idea, and so he will communicate his vision for the project to the rest of the team. 

* Jason Bensel:

Work role: Stockroom. The stockroom role is responsible for taking inventory of materials present in the storage space.

Developer assignment: Technology consultant. Jason has the most experience working with the solution stack being used in this project. As such, his expertise will be leveraged against any roadblocks the team members may run into during development.

* Brett Greenman:

Work role: Maintenance. Maintenance is responsible for setting up recurring orders.

Developer assignment: Integration and documentation. Brett will be responsible for making sure the integration of each developer’s contributions goes smoothly. He is also responsible for making sure documentation of project progress and functionality is up-to-date. 

## Work Policies
Each team member will be responsible for weekly progress in their work role as well as keeping in contact with the other developers. Team meetings are expected to happen at least twice a week on the GVSU Allendale campus, with additional meetings being scheduled as necessary. Each developer will also be expected to make use of the team’s Slack channel in order to quickly communicate ideas and needs to each other. Outside of team meetings, each developer will be allowed to work on the project when and where they see fit. However, it is expected that integration of code will occur on a weekly basis in order to make sure that the features are working together as planned. 

The structure of contributing to the project’s code repository will be structured in three tiers, as described below: 

* Master branch - This branch will only contain features that are completed and thoroughly tested. The code in this branch will be our deliverable product.

* Primary dev branch - This branch will contain code that is being integrated and tested. Developers will primarily contribute to this branch when they are confident that features they are contributing are complete and ready to be integrated.

* Individual dev branches - Each developer will have their own branch in which they’ll push code at intervals they see fit. Once they are confident that their code is ready, they will merge with the primary dev branch previously described. 

	
## Sprint Planning
This is an overview of the features that the team expects to implement for each sprint. For a comprehensive list of components to be implemented, please check our Github repository’s task list (ZenHub extension for Chrome is required). https://github.com/redheadedrod/cis467-amp-cmms#boards?repos=78293223

* Sprint 1

Our first sprint is likely to have a slow start as the developers learn how to use the solution stack we will be using for the project. However, the team expects to have a basic set of models, views, and controls (from the MVC model) to deliver for the first sprint. 

* Sprint 2

During sprint two we plan to finish implementation of the database and have a set of robust screens for the work roles. During this phase we will also implement user authentication and begin working to resolve security issues both in information structure and encrypting communications. 

* Sprint 3

The third sprint will have the team shifting focus first to iteration on the UI, focusing on optimizing the user experience. Once this and any tasks left in our backlog have been completed, the team will move forward to extend the project’s functionality to other features covered in Rodney’s project proposal (see link below). 

https://docs.google.com/document/d/1U8UzYCnD03DXrOJgOrkoSX-Lx4NLzbJ5Dq3i0TI818A/edit
