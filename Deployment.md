# Deployment Strategy
This will be the documentation of how the application will be distributed. I attempted to keep this as simple as possible, from providing the release of the application, to how a user would install. This application is built with `gradle` and has custom install options to allow the user directly put where they want there application to load.
## Installing as a User
[Application Releases](https://github.com/PatRakowicz/co2_energy_environment_app/releases)
### Portable
1. Go to the provided link above
2. Select `CO2EmissionsApp-Portable-#.zip` and should download
3. Unzip the provided folder
4. Launch the provided `CO2EmissionsApp.exe`
5. When the application boots you will need to connect to a database that is pre-configured *See Database Configuration*
### Installer
1. Go to the provided link above
2. Select `CO2EmissionsApp-Installer-#.exe`
3. Proceed with the provided app installer
4. Should have installed to your start menu and desktop app
5. Launch application, you will need to connect to a database that is pre-configured *See Database Configuration*
## Application Requirements
- **Operating System:** Windows 10/11 (future macOS 12+)
- **Memory (RAM):** 512 MB minimum
- **Disk Space:** ~200MB for application install
- **Network:** For current database, Western Encrypted network is needed for current database
## Database Configuration
Given the context of this application, a MySQL server is provided and configured and will need to have the user be logged into the Western Encrypted network, and connect with the `IP - radyweb.wsc.western.edu` and then the user and pass will be provided externally.

- **Database:** MySQL Server 8.0+
- **Database Name:** wcuemissions (needed for application)
- *For admin* you will need read/write permissions for the database
*MySQL Schema*
![[WCU Emissions Project ERD.png|600]]

### Backup Database to a .sql file
1. Login to the current mysql server and make sure you have access to the wcuemissions schema
2. `mysqldump -u provided_username -p wcuemissions > emissions_backup.sql` - This will require you to use your password once you have ran this command. Then it should save a backup of the database to allow you to run it in another mysql server.
## Current Build Method
We are using `Gradle` to build our application for deployment because it allows for more customization, and scalable way to manage dependencies, as well as create a platform-specific installer. 
#### Prerequisites
Before building, make sure you have the following installed:

| Tool        | Version              | Notes                                                           |
| ----------- | -------------------- | --------------------------------------------------------------- |
| Java JDK    | 17 or higher         | [Download](https://www.oracle.com/java/technologies/downloads/) |
| Gradle      | Wrapper used         | No need to install globally                                     |
| WiX Toolset | 3.11+ (Windows only) | Required for `.msi` installer via JPackage                      |

> Linux/Mac users should ensure `jpackage` is available in their JDK.
### Build & Run Instructions
*Tested in windows environment currently, unknown in Linux/macOS*
1. gradlew clean
2. gradlew build
3. gradlew run (test the application locally)
4. gradlew jlink (Runtime Image)
5. gradlew jpackage (Packaged as native installer)

