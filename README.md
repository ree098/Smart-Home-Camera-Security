\# Smart Home Camera \& Visitor Detection System



A secure Smart Home Camera system built for the \*\*SW341 - Software Security Engineering\*\* course. This project simulates a home security camera that detects motion, captures visitor snapshots, and uploads them securely to a Java Spring Boot backend. It includes a JavaFX desktop application for Residents to view events and a simulated camera uploader.



\# Team:

It was me and 4 other members for the course project. 



\---



\## Setup \& Run Instructions



\### 1. Prerequisites

Ensure you have the following installed on your machine:

\*   \*\*Java JDK 17\*\* or higher

\*   \*\*Maven\*\* (for building the Spring Boot backend)

\*   \*\*MySQL\*\* (Database)

\*   \*\*Git\*\*



\### 2. Database Setup

1\. Open your MySQL client (e.g., MySQL Workbench or command line).

2\. Create a new database named `smart\_home\_camera`.

3\. Run the SQL schema provided in the project (`database/schema.sql`) to create the `users`, `events`, `logs`, and `share\_links` tables.



\### 3. Environment Variables

The backend requires specific environment variables to run securely. Set these in your IDE (IntelliJ, Eclipse) or terminal before running the application:

\*   `DB\_USER`: Your MySQL username (e.g., `root`)

\*   `DB\_PASSWORD`: Your MySQL password

\*   `JWT\_SECRET`: A secure 32-character string for signing tokens.



\### 4. Run the Backend (Spring Boot)

1\. Open a terminal and navigate to the backend folder.

2\. Run the application using Maven:

&#x20;  ```bash

&#x20;  mvn spring-boot:run



\## How to Run the Camera Simulator \& UI 

\### Step 1: Start the JavaFX Application

1\. Open the `CameraUI.java` file in your IDE.

2\. Run the `main` method. The Login screen will appear.

3\. Click "Sign up" and register a new Resident account.

4\. CRITICAL STEP: Because SMS is mocked for this prototype, look at the Backend Server Console (where you ran `mvn spring-boot:run`). You will see a printed message: `Your Login PIN is: XXXX`.

5\. Go back to the UI, enter your Email, Password, and that 4-digit PIN to log in.

6\. After logging in, look at the IDE Console. You will see `JWT\_TOKEN=eyJhbG....`. Copy this token.



\### Step 2: Setup and Run the Camera Simulator

The camera simulator works by monitoring a folder on your computer. When you put an image in this folder, it simulates a camera detecting a visitor and uploads it to the server.



1\. Fix the folder path: Open `CameraSimulator.java`. Look at line 15:

&#x20;  ```java

&#x20;  private static final Path WATCH\_DIR = Paths.get("C:/Users/alqha/Videos/CamSim");

Change `alqha` to your actual Windows username. (The folder will be automatically created if it doesn't exist).



2\. Pass the Token: In the `main` method of `CameraSimulator.java`, replace the default `"JW-Token"` with the JWT token you copied from the UI console.

&#x20;  ```java

&#x20;  public static void main(String\[] args) throws Exception {

&#x20;      String token = "PASTE\_YOUR\_JWT\_TOKEN\_HERE"; 

&#x20;      new CameraSimulator(token).startWatching();

&#x20;  }



3\. Run the Simulator: Run the main method of CameraSimulator.java.



4\. Simulate a Visitor:

* Drop any .jpg or .png picture into the C:/Users/YOUR\_USERNAME/Videos/CamSim folder.
* Look at the Simulator console. It will print Uploaded filename.jpg -> HTTP 200.

Go back to your JavaFX Dashboard, click "Display Latest Event", and your image will appear.



\##  Security Features Implemented



\*  Authentication:\*\* BCrypt password hashing (cost 12) + JWT (HS256, 1-hour expiry).

\*  Multi-Factor Authentication (MFA):\*\* Mock SMS PIN verification.

\*  Brute-Force Protection:\*\* Account lockout for 15 minutes after 5 failed login attempts.

\*  Authorization:\*\* Server-side Role-Based Access Control (RBAC) using `@PreAuthorize`.

\*  Data Privacy:\*\* Automatic deletion of events after 30 days (`RetentionService`).

\*   Input Validation:\*\* Protection against SQL Injection using PreparedStatements.

