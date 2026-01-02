# Sprint 3 GUI Documentation

## Schematic

<img width="822" height="509" alt="Screenshot 2026-01-02 at 21 38 08" src="https://github.com/user-attachments/assets/9191de91-fd9b-46d1-b469-71d602e13804" />

## Class Diagram

<img width="1458" height="797" alt="Sprint3GUIDocDiagram" src="https://github.com/user-attachments/assets/a35a8bfa-36fe-4deb-9e96-c9bc25f1c243" />

## Documentation

- Developed a graphical user interface using JavaFX to provide an interactive front-end for the SpareB&B booking system.
- Implemented a master–detail layout using JavaFX layout containers (VBox, HBox) to clearly separate users, accommodations, and system actions.
- Created a user selection panel using a ListView<User> that allows users to be selected dynamically at runtime.
- Added a dedicated user details section beneath the user selector, which displays: User name, Email address, Loyalty points, a list of current bookings
- Implemented event listeners on the user selector so that the user details panel updates automatically when a different user is selected.
- Created an accommodation selection panel using a ListView<Accommodation> to display available bookable items.
- Used custom cell factories to control how users and accommodations are displayed within ListView components.
- Implemented booking and release actions using JavaFX buttons, connected to the underlying booking logic via event handlers.
- Ensured the GUI provides user-friendly feedback by displaying system messages in a read-only output area.
- Integrated Java Streams within the GUI layer to format and display lists of bookings and facilities efficiently.
- Maintained a clear separation of concerns, with all business logic handled by manager classes (BookingManager, RewardManager) and the GUI limited to presentation and interaction logic.
- Ensured the GUI is fully driven by the Sprint 2 domain model, without duplicating or re-implementing booking logic within the interface.
- Made the Users and Accommodations columns the same width using matching min widths and equal HBox growth priorities
- Increased initial window size and added minimum dimensions for better usability
- Made title much larger (56pt), extra bold serif font with dramatic drop shadow and letter spacing for a premium, luxurious feel
- Added cell factories to both userListView and accommodationListView so they show clean names (e.g., "Jack Turner", "City Centre Flat") instead of "sprintone.User@..."
- Created a new TextArea below the accommodations list (mirroring the User Details panel)
- Implemented selection listener to display name, location, price per night, facilities, and type-specific details (bedrooms/bathrooms for flats, stars/rooms for hotels, pool size for villas)
- Light grey background, dark grey panels with borders
- Light text on labels, buttons, and controls
- Styled buttons with custom colours (red for Book, blue for Release)
- Created coloured labels and swapped them into the VBox panels for consistent light text
- Added and improved getters in Accommodation class
- Added getLocation(), getPricePerNight(), and getFacilities() to support displaying details in the GUI
- Added forced refresh of the currently selected user's details in both handleBooking() and handleRelease() methods
- Ensured the User Details panel always reflects the latest booking state (shows "No current bookings" correctly after release)
- I ran into a persistent bug in my SpareB&B system: after booking and then releasing an accommodation, the User Details panel still showed the old booking instead of "No current bookings." I initially tried fixing it in the GUI by forcing refreshes after booking or releasing, but the updates remained inconsistent. Eventually, I traced the problem to the BookingManager class—when releaseBooking was called, it cancelled the booking and freed the accommodation but left the cancelled Booking object in the master list. Even though getBookingsForUser filtered out inactive bookings, this stale data caused issues. Adding bookings.remove(found) to fully delete the cancelled entry cleaned up the data model, allowing the GUI's simple refresh calls to work perfectly and display the correct "No current bookings" message every time.

## Finished Application

<img width="1128" height="678" alt="Screenshot 2026-01-02 at 21 39 52" src="https://github.com/user-attachments/assets/3ea47912-bfb0-4db2-9aea-8f2d2cbea71c" />

<img width="1128" height="678" alt="Screenshot 2026-01-02 at 21 40 22" src="https://github.com/user-attachments/assets/0f9c2028-c98c-4bdb-8ed5-f0499d9bdd55" />

## User Stories

- As a user, I want to view a list of available accommodations in a graphical interface, so that I can easily browse bookable items.
- As a user, I want to select an accommodation from a list, so that I can attempt to book it.
- As a user, I want to receive visual feedback when a booking succeeds or fails, so that I understand the system state.
- As a user, I want to select myself from a list of users, so that bookings are associated with the correct person.
- As a user, I want to release a booking through the GUI, so that the accommodation becomes available again.
- As a system operator, I want the GUI to reuse the Sprint 2 booking logic, so that business rules remain consistent.
- As a developer, I want to use Java Streams to filter or display data efficiently, so that the code is concise and readable.

## Programming Paradigms

- The system is built using object-oriented programming by representing core concepts as classes, such as User, Accommodation, Booking, and their subclasses (Flat, Hotel, LuxuryVilla). For example, the GUI interacts with these objects in MainGUI.java when creating bookings using BookingManager.makeBooking(user, acc).

- Declarative programming is used in the construction of the user interface by describing what the layout should contain rather than how it should be drawn. For example, JavaFX layout containers such as VBox and HBox are used in MainGUI.java to define the structure of the interface.

- The JavaFX GUI follows an event-driven approach, where the program reacts to user actions such as button clicks and list selections. For example, in MainGUI.java, the methods handleBooking() and handleRelease() are triggered using setOnAction() when the user clicks the “Book Selected” or “Release Selected” buttons.

- The application uses design patterns to improve structure and maintainability. For example, the Singleton pattern is used in BookingManager.getInstance() and RewardManager.getInstance() to ensure only one instance exists, and the Observer pattern is used where User objects observe RewardManager to receive loyalty point updates.