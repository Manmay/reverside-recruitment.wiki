## Development Environment Setup :

### Pre-requisite :
- Install JDK 1.6 above
- Install Git
- Install Gradle 2.2
- Install IDE (Eclipse/IntellijIDEA/Netbeans/Android Studio(for Android))

### Setup :
 1. **Command Line**
- Download source code using `git clone https://github.com/Manmay/reverside-recruitment.git`
- Change the directory to project directory.(`cd reverside-recruitment`)
- Build project  with `gradle build`
- Import project as a gradle project into your IDE.(During import use use local gradle distribution with gradle 2.2 installed in system)
 2. **Though IDE(Intellij IDEA or Android Studio)**
* In the IDE Menu Go to **VCS>Checkout from Version Control>Github**
* If your IDE is properly set for git and github, it will ask for **Vcs Repository URL**, **Parent Directory and Directory Name**. Put the above URL into Vcs Repository URL and click **clone**.
* in **Import Project from Gradle** choose either **Use customizable gradle wrapper** or **Use local gradle disribution** and press **Ok**.(For best result install Gradle 2.2 and choose use local gradle disribution)
* Build and run the project.


### Standard Practice :
- Pull the codebase regularly, at least twice daily
- Commit after small meaningful change with proper comment
- Push the code after a meaningful change to the codebase
- Pull the code every time before you push
- Build the code without skipping tests before push
- Don't push if the build is broken, push only after fixing the build 