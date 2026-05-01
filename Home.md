Welcome to the CS690-FinalProject wiki!

## Scenario
**A Day in the Life of Noah**

**Morning**

Noah opens their laptop to finalize plans for an upcoming road trip. The trip has been on the calendar for weeks, but the details still feel a bit scattered. There are hotel reservations saved in an email, notes about restaurants scribbled in a notebook, and a vague list of stops stored on Noah’s phone. 
Scrolling through emails, Noah mutters, “Where did I put that confirmation number?” After a few minutes of searching, it turns up—but the process has already eaten into the morning. 

**Late Morning**

Noah takes a coffee break and opens a map app to double-check the driving route. It seems straightforward, but some of the stops feel a bit out of the way. Noah wonders if there’s a better way to organize everything into a single plan, something that lists the destinations day by day. 
A coworker mentions using an online planner for trips, but Noah shakes their head. “I don’t want to sign up for another app. I just need something simple to keep my stops in order.” 

**Lunch**

At lunch, Noah scrolls through restaurant reviews for one of the planned stops. A few options sound promising, but there’s no easy way to save them for later. A napkin becomes the default solution, with a hastily scribbled list of “pizza,” “tacos,” and “coffee.” 
Noah laughs at the growing stack of random notes. “This isn’t helping.” 

**Afternoon**

Noah gets a call from a travel buddy, asking about the itinerary. “When are we supposed to check in at the hotel again?” they ask. Noah flips through papers and opens the notes app on their phone but can’t find the exact time. “I’ll check and text you later,” Noah says, trying not to sound annoyed. 
After the call, Noah adds another sticky note to the pile: “Consolidate trip details.” 

**Evening**

Sitting at the dining table, Noah looks at the scattered notes, emails, and screenshots. There’s a list of stops, some vague restaurant ideas, and hotel details—but it’s all fragmented. The excitement for the trip is turning into stress, but Noah doesn’t have the energy to fix it tonight.

## Business Requirement
Develop a console-based trip planning application that allows users to organize and easily access all trip-related information (itinerary, reservations, notes, etc.) in one place to improve efficiency and reduce stress while planning trips.

### Use Cases
* UC1: Create and manage trips
  * [FR1: System shall let user create a new trip.](https://github.com/Porgelo/CS690-FinalProject/issues/1)
  * [FR2: System shall let user set trip start and end dates.](https://github.com/Porgelo/CS690-FinalProject/issues/2)
* UC2: Add and view scheduled stops
  * [FR3: System shall let user schedule stops on specific days.](https://github.com/Porgelo/CS690-FinalProject/issues/3)
  * [FR4: System shall display all stops scheduled for any given day.](https://github.com/Porgelo/CS690-FinalProject/issues/4)
* UC3: Store reservation details
  * [FR5: System shall let user store hotel reservation details (check-in/check-out times, confirmation #, etc.).](https://github.com/Porgelo/CS690-FinalProject/issues/6)
  * [FR6: System shall let user view reservation details.](https://github.com/Porgelo/CS690-FinalProject/issues/7)
* UC4: Save notes and ideas
  * [FR7: System shall let user add and delete text notes.](https://github.com/Porgelo/CS690-FinalProject/issues/8)
  * [FR8: System shall let user view saved text notes.](https://github.com/Porgelo/CS690-FinalProject/issues/9)
* UC5: View trip plan
  * [FR9: System shall display all trip details in a summary view.](https://github.com/Porgelo/CS690-FinalProject/issues/10)
  * [FR10: System shall let user search specific trip information.](https://github.com/Porgelo/CS690-FinalProject/issues/11)
  * [NFR1: Display must be clear and readable in console format (Usability).](https://github.com/Porgelo/CS690-FinalProject/issues/12)

## Constraints
* The UI will be console-based.
* Have to use dotnet latest version (.NET 10.0 currently)

## Prioritization
Requirements are prioritized based on how directly they address Noah's main problem of difficulty in accessing scattering trip information and details.

### High Priority
* FR1, FR2, FR3, FR5, FR6, FR7, FR8, FR9
  * These are high priority because they directly solve the core issue of merging together and accessing trip information.
### Medium Priority
* FR4, FR10, NFR1
  * These are medium priority because they improve organization and usability of system but are not required at a basic level.

## Prototype

<img width="870" height="971" alt="CS690-FinalProject excalidraw" src="https://github.com/user-attachments/assets/8281d987-63a5-4d9e-b9b4-2421fb80d6dc" />
