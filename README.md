# Disaster Alert System - Database Architecture 🚨

A robust, BCNF-normalized relational database designed for real-time disaster alert dissemination, resource allocation, and crisis management. This project was developed as part of the academic coursework at Dhirubhai Ambani Institute of Information and Communication Technology (DA-IICT).

## 📌 Project Overview
The system serves as a backend architecture to connect disaster management agencies, on-ground volunteers, and civilians. It handles the structural relationships required for sending early warnings, tracking meteorological data, crowdsourcing incident reports, and managing shelter capacities and inventories.

## ⚙️ Key Features
* **Real-Time Alerts:** Tracks active, expired, and cancelled disaster warnings mapped to specific locations and issuing agencies.
* **Resource & Shelter Management:** Monitors emergency shelters, real-time occupancy vs. capacity metrics, and tracks inventory expiration dates.
* **Volunteer Coordination:** Manages volunteer skills, availability status, and active deployments to specific shelters.
* **Incident Reporting System:** Allows users to submit timestamped reports with media proof, which are verified or rejected by official agencies.
* **Weather Tracking:** Integrates location-based forecasts (temperature, precipitation, wind speed, UV index) to dynamically identify high-risk environmental zones.

## 🗄️ Database Schema
The database consists of 18 tables, fully normalized to Boyce-Codd Normal Form (BCNF):
* **Core Entities:** `Agency`, `User`, `Disaster`, `Location`, `Shelter`, `Resource`.
* **Operational Logic:** `Alert`, `Forecast`, `Incident_Report`, `Notification_Log`.
* **Mapping/Relational Tables:** `Safety_Rules`, `Volunteer`, `Volunteer_Skill`, `Volunteer_Assigned_Shelter`, `Inventory`, `Report_Verification`, `User_Subscribes_Location`, `Feedback`.

## 📂 Repository Structure
* `DDL scripts.pdf`: Contains all table creation logic, including primary keys, foreign keys, `UNIQUE` constraints, and cascading rules.
* `Sample Data.pdf`: Includes `INSERT` statements to populate the database with mock agencies (e.g., NDMA, SDRF, IMD), users, locations, and weather data for testing.
* `Queries.pdf`: A comprehensive suite of 50 analytical SQL queries addressing complex business logic (e.g., finding shelters with low stock, identifying high-risk zones, and detecting understaffed shelters).
* `ERDiagram.pdf` & `RSDiagram.pdf`: Visual representations of the Entity-Relationship model and Relational Schema.
* `ERD and relational schema with normalization proofs.pdf`: Documentation explicitly outlining the functional dependencies and verifying BCNF compliance.

## 🚀 Setup & Installation
1. **Prerequisites:** Ensure you have PostgreSQL installed on your system. 
2. **Clone the Repository:** Download the project files to your local environment.
3. **Initialize the Schema:** Open your terminal, connect to your database instance, and execute the contents of the DDL scripts to build the table structure.
4. **Load Sample Data:** Execute the insert statements from the Sample Data file to populate the database.
5. **Run Queries:** Test the system's analytical reporting capabilities by executing queries from the Queries file.

---
**Author:**
Naisargi Chaudhari (202401411)
