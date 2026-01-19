# Library-Management-System

## Description

This project is a **Library-Management-System**, designed to handle book lending, user registration, and author management. It features a clean, responsive interface and is built using robust software development tools.

### Technologies Used

**Frontend:**
*   HTML
*   CSS (Bootstrap)
*   JavaScript

**Backend:**
*   Java
*   Spring Boot
*   REST APIs

**Database:**
*   MySQL

## Prerequisites

Before you begin, make sure you have the following installed:
*   **Eclipse IDE** (Enterprise Edition recommended for Java backend)
*   **MySQL Workbench** (for the database)
*   **VS Code** (for frontend development)
*   **Live Server Extension for VS Code** (for running HTML files locally)

---

## Step 1: Backend Setup Instructions

1.  **Import the Backend Project into Eclipse:**
    *   Open **Eclipse IDE** and click on **File > Import**.
    *   Choose **Existing Maven Projects**, then browse and select the `backend/project` folder in your project directory.
    *   Import the project into Eclipse.

2.  **Configure Server Port:**
    *   By default, the backend will run on `localhost:8080`. You can change this if needed by modifying the `application.properties` file:
        *   Navigate to `src/main/resources/application.properties`.
        *   Update `server.port=your_port` (default is 8080).

3.  **Configure MySQL Database:**
    *   Since no SQL dump file is included, you must set up your database manually or ensure your environment variables are configured.
    *   **Option A: Environment Variables**
        *   Set the following environment variables on your system:
            *   `DB_URL`: `jdbc:mysql://localhost:3306/your_database_name`
            *   `DB_USERNAME`: `your_mysql_username`
            *   `DB_PASSWORD`: `your_mysql_password`
    *   **Option B: Direct Configuration (Not Recommended for Production)**
        *   Open `src/main/resources/application.properties`.
        *   Replace the variables with your actual credentials:
            ```properties
            spring.datasource.url=jdbc:mysql://localhost:3306/your_database_name
            spring.datasource.username=your_username
            spring.datasource.password=your_password
            ```
    *   *Note: Ensure the database specified in the URL exists in your MySQL server.*

4.  **Run the Backend Application:**
    *   In **Eclipse**, go to the **Package Explorer** and navigate to the package `com.capgemini.project`.
    *   Inside the package, locate the class `ProjectApplication.java`.
    *   Right-click on this class and choose **Run As > Java Application**.
    *   The backend server will start running and should be accessible at `localhost:8080`.

---

## Step 2: Frontend Setup Instructions

1.  **Install Required Extensions in VS Code:**
    *   Make sure you have the following extensions installed in **VS Code**:
        *   HTML support
        *   Live Server

2.  **Configure API Paths:**
    *   If you modified the backend port (default 8080), ensure you update the API calls in the frontend JavaScript files (e.g., inside script tags in `.html` files or separate `.js` files) to match the new URL.

3.  **Open Frontend in VS Code:**
    *   In **VS Code**, open the project folder.
    *   Navigate to `index.html` (this is usually the login or landing page).
    *   Right-click on the file and select **Open with Live Server**.
    *   The frontend will open on a local server (usually at `localhost:5500`).

---

## Step 5: How to Run the Project

1.  **Running the Backend:**
    *   Locate `ProjectApplication.java` under `com.capgemini.project` in Eclipse.
    *   Right-click and choose **Run As > Java Application**.
    *   Verify the console shows the application has started.

2.  **Running the Frontend:**
    *   Open **VS Code** and navigate to `index.html`.
    *   Right-click and select **Open with Live Server**.
    *   Your default browser will launch the application.

---

## Troubleshooting

*   **Eclipse Configuration Issues:**
    *   Ensure you are using Eclipse Enterprise Edition with Maven support.
    *   Right-click the project > **Maven** > **Update Project** to resolve dependency issues.

*   **MySQL Connection Issues:**
    *   Double-check that your `application.properties` or environment variables match your running MySQL instance details.
    *   Ensure the MySQL service is running.

*   **Live Server Not Working:**
    *   Verify the extension is installed and enabled.
    *   Ensure you are opening an `.html` file.
