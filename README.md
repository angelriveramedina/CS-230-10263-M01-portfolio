# CS 230 – Module Eight Journal
## Draw It or Lose It – Software Design Project

### Project Overview

The client for this project was The Gaming Room. They already had an Android game called Draw It or Lose It and wanted to expand it so that more users could play on different platforms.

The game is based on teams guessing images displayed on the screen. Each game has four rounds, and players must identify the drawing before the time runs out. The client wanted a web-based application that could support multiple users at the same time and work across Windows, Linux, Mac, Android, and iOS.

The main requirements included supporting multiple teams and players, managing game sessions, displaying drawings, keeping track of scores, and allowing users on different platforms to communicate with the same backend server. The application also needed to be reliable, secure, and capable of supporting thousands of players.

### What did you do particularly well in developing this documentation?

I think I did well in organizing the information and explaining the different parts of the software design. I evaluated different operating systems and compared their advantages, disadvantages, hosting capabilities, and costs.

I also did a good job identifying the importance of using a common web-based interface. This would allow users to access the game through different devices without requiring a completely separate application for every operating system. I tried to explain the technical information in a way that both the client and development team could understand.

### What about the process of working through a design document did you find helpful when developing the code?

Working through the design document helped me understand the application before thinking about its implementation. It gave me a clearer picture of what the client wanted and what the application needed to accomplish.

The UML diagrams and class descriptions were especially helpful because they showed how the different objects and components would relate to each other. Planning the classes, responsibilities, and relationships in advance makes coding easier because there is already a basic structure to follow.

It also helped me think about issues such as scalability, security, and communication between different parts of the application instead of focusing only on the user interface.

### If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

If I could revise one part of my documentation, I would improve the distributed systems and network architecture section. I explained how different platforms could communicate with the server, but I would like to provide more technical details about how the components interact.

For example, I would include a more detailed architecture diagram showing the relationship between the client interface, web server, application server, database, and image storage. I would also explain how the application handles disconnected users, server failures, and reconnecting players during an active game.

This would make the document more useful for developers because it would provide a clearer picture of how the complete system should work.

### How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?

I interpreted the client's needs by focusing on the main goal of expanding Draw It or Lose It beyond Android devices. The client wanted users to access the game from different operating systems while still participating in the same game environment.

Based on this requirement, I recommended a web-based application with a centralized backend server. I also considered the need to manage players, teams, game sessions, drawings, timers, and scores. Security and scalability were included because the application could have thousands of users.

Considering user needs is important because software is developed to solve a particular problem. If developers focus only on the technical side without understanding what users actually need, they may create something that does not meet the client's expectations. Understanding requirements early helps avoid unnecessary development work and makes the final product more useful.

### How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?

My approach to software design was to first understand the client's requirements and identify the main features of the application. After that, I considered the different platforms, system architecture, and technologies that could support those requirements.

I found it useful to break the application into smaller components and identify the responsibilities of each component. UML diagrams also helped me understand the relationships between classes and how the system could be organized.

In the future, I would follow a similar approach by gathering requirements, identifying the main system components, creating UML diagrams, evaluating suitable technologies, and considering security and scalability from the beginning. I would also create a basic prototype and test important features before moving forward with the complete application.

Overall, this project helped me understand that software development involves more than writing code. Planning, documentation, architecture, and understanding the client's requirements are all important parts of developing a successful software application.

### AI Usage Acknowledgment

I used ChatGPT as a support tool to help organize and improve the wording of this reflection. I reviewed the responses and made adjustments to reflect my understanding of the course projects.</
