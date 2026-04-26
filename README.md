# CS-230

CS 230: Operating Platforms - Software Design Portfolio
Project Overview: The Gaming Room
The client for this project was The Gaming Room, a company looking to expand their Android-exclusive game, "Draw It or Lose It," 
into a multi-platform web application. My role was to design a distributed software architecture that allows the game to run seamlessly across Windows, Mac, Linux, and mobile devices. 
The core requirements focused on refactoring the backend to support multiple teams and players, maintaining strict data integrity through unique naming conventions,
and ensuring efficient memory usage by enforcing a single instance of the game service.

Reflection
What did you do particularly well in developing this documentation?

I believe I was particularly effective in the platform evaluation and the technical recommendations sections.
By deeply analyzing the differences between traditional operating systems and mobile platforms, I was able to provide a clear, cost-justified rationale for using a Linux-based backend.
Additionally, I am proud of the UML Domain Model, as it clearly illustrates the inheritance structure and the application of the Singleton and Iterator patterns to solve specific business constraints.

What about the process of working through a design document did you find helpful when developing the code?

Working through the design document first acted as a vital roadmap. 
Identifying constraints like memory limitations and the need for unique entity identification before writing a single line of code allowed me to select the right design patterns (Singleton and Iterator) immediately.
This preemptive planning prevented architectural errors that would have been difficult and time-consuming to fix during the actual development phase.

If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

If I were to revise one part, I would expand the security section to include more detailed network topology diagrams. 
While the current document covers essential protections like HTTPS and firewall configurations, adding a visual representation of how data flows through a load balancer and into private subnets would provide even more
clarity for the development and DevOps teams
during implementation.

How did you interpret the user’s needs and implement them into your software design? Why is it so important to consider the user’s needs when designing?
I interpreted the user's needs by prioritizing accessibility and responsiveness.
I chose a web-based approach so that players could join a game instantly from any browser without needing a bulky native installation.
Considering user needs is critical because a software’s technical excellence is irrelevant if it doesn't provide a smooth, low-latency, and intuitive experience. 
The design choices, such as "lazy loading" for high-definition images, were made specifically to protect the user's device performance and data usage.

How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?
My approach was top-down and platform-aware.
I started by defining the high-level object relationships via UML and then analyzed the specific limitations of the target operating systems (memory, storage, and licensing).
In the future, I will continue to use this method of assessing environmental constraints early. I would also add a "proof of concept" phase for the most difficult technical requirements to validate the architecture before 
finalizing the full design documentation.
