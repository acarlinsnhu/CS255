# CS255 Systems Analysis and Design

## DriverPass Project Reflection

### Project Summary

Liam, the owner of DriverPass, wanted to address the number of students struggling to pass their DMV driving tests. His idea was to give students access to practice tests, instructional materials, and driving lessons through a single website. Part of the challenge was designing something that worked just as well for the employees managing appointments and customer records as it did for the students preparing for their tests.

### Strengths

I think some of my strongest work went into designing the reservation process. DriverPass only had ten vehicles and ten instructors, so I paid particular attention to how appointments could overlap. Something as simple as a student booking online while the secretary schedules another customer could create a conflict. I accounted for this in my diagrams and made sure an unsuccessful reservation would not reduce the student's remaining driving hours.

### Areas for Improvement

If I revisited these projects, I would spend more time on the visual layout of the system. I documented what information belonged on the student dashboard and what employees needed to access, but there is a difference between describing an interface and actually seeing how it might look. Developing a few interface mockups could have helped me identify problems with navigation and organization that were less apparent in the written requirements.

### Understanding User Needs

While working through the interview transcript, I noticed that several users needed access to the same information for entirely different reasons. A student needs the schedule to book a lesson, while the secretary needs it to coordinate appointments across the business. Those differences influenced how I organized permissions and designed the reservation process. Understanding how people intend to use the software matters because even a small inconvenience can become frustrating when someone encounters it every day at work.

### My Approach to Software Design

I prefer to understand the individual processes of a system before deciding how its technical components should fit together. Working with UML diagrams helped me develop that approach throughout this course. The sequence diagram was particularly useful because it made me consider what should happen when a reservation fails. For future projects, I want to continue breaking larger systems into smaller processes and identifying potential problems before writing code. I also see value in reviewing those designs with the client before making decisions about requirements that were left open during the initial interview.
