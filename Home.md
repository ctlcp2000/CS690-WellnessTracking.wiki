Welcome to the CS690-BusShuttleProject wiki!

# Project Summary
## A Day in the Life of Emily

### Morning
Emily wakes up feeling a bit off—a dull headache and some lingering fatigue from the day before. She shrugs it off as stress and moves on with her morning routine. As she's getting dressed, she remembers her doctor asking last month about how often she's been getting headaches. Emily thinks, "If I'd kept track of these things, I might have had an answer." But the thought fades as she rushes out the door.

### Late Morning
At work, Emily has another headache. She grabs some painkillers from her bag and wonders if she's been taking them too often. How many did she take last week? She tries to remember but quickly gives up. Her coworker Sarah shares that she's been tracking her migraines in a journal. "It helps me spot patterns," Sarah says. Emily nods, thinking it's a good idea, but she doesn't want to carry around a notebook everywhere.

### Lunch
Over lunch, Emily browses an article about managing chronic symptoms. It mentions keeping a record of when symptoms occur, their severity, and possible triggers. "That sounds helpful," she thinks, but the idea of jotting everything down feels tedious. She makes a mental note to try something simple, like recording just the date and severity of her headaches—but then gets distracted by an email from her boss.

### Afternoon
Emily's doctor texts her a reminder for her upcoming appointment. "Don't forget to bring notes on any new symptoms," the message says. Emily stares at the message, realizing she has no notes to bring. She tries to remember her last headache before today, but everything blurs together. "How am I supposed to remember all this?" she mutters.

### Evening
Back home, Emily feels frustrated about her lack of organization. Her symptoms come and go, and she's always too busy to keep track. "There has to be a simpler way to handle this," she thinks, but the thought drifts away as she prepares dinner.

# Business Requirement
Improve Emily's health & well-being by allowing her to effectively communicate with her doctor and manage her medication

# Use Cases
### UC1: Track time of headache occurrence
* [FR1: Allow Emily to enter date and time of occurrence](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/3)
* [FR2: Verify valid time and date are valid](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/4)
* [FR3: Confirm selection](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/5)
* [USE-1: Emily should be able to enter her information in under 30 seconds](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/6)
#### Activity Diagram
<img width="101" height="297" alt="UC1 - Track Headache Datetime" src="https://github.com/user-attachments/assets/665be698-f64b-4495-ba47-41576c3a2243"/>

### UC2: Track headache severity
* [FR1: Ask Emily the severity of her headache](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/7)
* [FR2: Select severity from option 1-5](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/8)
* [FR3: Confirm selection](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/9)
* [REL-1: Emily should be able to enter her information without crashing the system](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/10)
#### Activity Diagram
<img width="101" height="297" alt="UC2 - Track Headache Severity" src="https://github.com/user-attachments/assets/4d482c66-f9d3-47f4-9d81-bd6cfea1dded"/>

### UC3: Track pain medication usage
* [FR1: Allow Emily to enter date and time she takes medication](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/11)
* FR2: Enter pain medication type
* FR3: Allow user to navigate back if the wrong type is entered
* FR4: Enter pain medication dosage
* [FR4: Confirm selection](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/12)
* [USE-1: Emily should be able to enter her information in under 30 seconds](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/13)
#### Activity Diagram
<img width="292" height="534" alt="Untitled" src="https://github.com/user-attachments/assets/e2122271-1055-40da-b6ad-89a83d42edc2" />

### UC4: Report aggregate data on pain medication usage
* [FR1: Enter date minimum date of medication usage](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/14)
* [FR2: Enter maximum date of medication](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/15)
* [FR3: Verify dates are valid](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/16)
* [FR4: Print type and dosages taken within that range](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/17)
* [PERF-1: Responses should be instantaneous](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/18)
#### Activity Diagram
<img width="309" height="650" alt="Untitled (2)" src="https://github.com/user-attachments/assets/f4a0d061-eb67-4932-aa47-4299d23c0f32" />

### UC5: Report on headache trends
* [FR1: Enter date minimum date of headache data](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/19)
* [FR2: Enter maximum date of headache data](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/20)
* [FR3: Verify dates are valid](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/21)
* [FR4: Print number of headaches in that range](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/22)
* [FR5: Print average severity in that time](https://github.com/ctlcp2000/CS690-BusShuttleProject/issues/23)
#### Activity Diagram
<img width="309" height="650" alt="image" src="https://github.com/user-attachments/assets/458ea929-07c9-47d7-bab2-ac5dd0219505" />

# Constraints
* The UI will be console-based.
* The project will be built using .NET 10

# Domain Model
<img width="674" height="450" alt="690 Class Diagram" src="https://github.com/user-attachments/assets/ff5ca179-0400-45d7-943f-c92af40595f6" />

# Architecture Diagram
<img width="613" height="224" alt="image" src="https://github.com/user-attachments/assets/e628ffd5-db05-4a99-a3e5-18da3409e3d9" />

# User Interface Design
<img width="337" height="142" alt="image" src="https://github.com/user-attachments/assets/cb6131cb-af55-49e2-b155-f9fc53a3301e" />
