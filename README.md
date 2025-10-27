🏠 Project Name

Smart Home Automation Simulator

📘 Project Description

The Smart Home Automation Simulator is a JavaFX-based desktop application that demonstrates Object-Oriented Programming (OOP) principles and design patterns through an interactive simulation of a smart home.
Users can control and monitor virtual smart devices such as lights, thermostats, and security cameras across different rooms.

The project emphasizes modularity, scalability, and clean architecture, using patterns like Factory, Observer, and State, making it ideal for both academic demonstration and portfolio showcasing for roles in IoT, embedded systems, or software development.

🧩 Features

✅ Add or remove smart devices dynamically using the Factory pattern
✅ Control devices (turn on/off, adjust brightness or temperature)
✅ Real-time event notifications (using the Observer pattern)
✅ Manage multiple rooms and group devices by location
✅ Extensible architecture for adding new device types easily
✅ Demonstrates SOLID principles and clean OOP design
✅ Interactive and user-friendly JavaFX interface

🏗️ Project Architecture

Class Structure (UML Overview):

Main (JavaFX Application):
Launches the UI and manages high-level logic, including the list of rooms.

Room Class:
Represents a room (e.g., Living Room, Kitchen). Contains a list of Device objects.

Device (Abstract Class):
Base class defining shared attributes (name, location, state) and methods (turnOn(), turnOff(), getStatus()).

Device Subclasses:

Light – brightness control

Thermostat – temperature control

SecurityCamera – snapshot simulation

🧠 Applied Design Patterns
Pattern	Purpose	Implementation
Factory	Enables dynamic creation of new devices	Used for adding new device types at runtime
Observer	Manages event notifications and UI updates	Devices notify UI when state changes
State	Manages On/Off behaviors without modifying class logic	Each device switches between OnState and OffState
🧱 OOP & SOLID Principles

Single Responsibility: Each class has one distinct function.

Open/Closed Principle: Add new device types without modifying existing code.

Liskov Substitution: Any subclass can replace the base class (Device).

Interface Segregation: Each device exposes only the relevant methods.

Dependency Inversion: The UI interacts with abstract Device, not specific subclasses.

🧰 Technologies Used

Language: Java

Framework: JavaFX

Concepts: OOP, Design Patterns, SOLID Principles

Tools: Eclipse IDE / IntelliJ IDEA

🚀 How to Run the Project

Clone the repository:

git clone https://github.com/<your-username>/Smart-Home-Automation-Simulator.git


Open the project in your Java IDE (Eclipse or IntelliJ).

Make sure JavaFX SDK is configured in your build path.

Run the Main.java file to start the simulator.

🧪 Future Enhancements

Integration with real IoT devices via MQTT or HTTP

Add sensors (motion, humidity, gas, etc.)

Implement scheduling and automation routines

Add user authentication and cloud data sync

👨‍💻 Author

Yashwanth M D# SmartHomeAutomationSimulator# Smart-Home-Automation-Simulator
