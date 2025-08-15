
# hello-java-maven
DAY-8
=======
Step-by-step guide commands to run a Maven Java build via Jenkins.

1️⃣ Create Project Structure


        mkdir -p hello-java-maven/src/main/java
        cd hello-java-maven


2️⃣ Start Jenkins in Docker

        docker run -p 8080:8080 -p 50000:50000 \
        -v jenkins_home:/var/jenkins_home \
        --name jenkins \
        jenkins/jenkins:lts


3️⃣ Get Jenkins Admin Password

        cat /var/jenkins_home/secrets/initialAdminPassword


4️⃣ Configure Tools in Jenkins

Navigate in browser to:
    Manage Jenkins → Global Tool Configuration
Add:
    1.JDK (e.g., JDK 11)
    2.Maven (e.g., Maven 3.8.6)

5️⃣ Create Jenkins Freestyle Project

In Jenkins UI:
New Item → Freestyle Project → Name: hello-java-maven
Build Step → Invoke top-level Maven targets
Goals: clean package

6️⃣ Build the Project

Click “Build Now” in Jenkins UI

7️⃣ Verify Output

Click build → Console Output
Look for:
    [INFO] BUILD SUCCESS


