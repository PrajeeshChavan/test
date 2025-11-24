# test


docker build -t name .
docker run -d -p 8080:8080 <image>



pipeline {
    agent any

    environment {
        DEPLOY_PATH = "/var/www/myhtmlapp"   // change to your server folder
    }

    stages {

        stage('Checkout') {
            steps {
                git url: 'https://github.com/your/repo.git', branch: 'main'
            }
        }

        stage('Deploy to File System') {
            steps {
                // Create folder if it doesn't exist
                sh 'mkdir -p $DEPLOY_PATH'

                // Clear old deployment files
                sh 'rm -rf $DEPLOY_PATH/*'

                // Copy all static files (HTML, CSS, JS, images)
                sh 'cp -r * $DEPLOY_PATH/'
            }
        }
    }

    post {
        success {
            echo "Static website deployed successfully!"
        }
        failure {
            echo "Deployment failed."
        }
    }
}





<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.blog</groupId>
    <artifactId>blog-website</artifactId>
    <version>1.0.0</version>
    <packaging>war</packaging>

    <name>Blog Website</name>

    <build>
        <finalName>blog-website</finalName>

        <plugins>
            <!-- Compiler Plugin -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>

            <!-- WAR Plugin -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-war-plugin</artifactId>
                <version>3.3.2</version>
                <configuration>
                    <warSourceDirectory>src/main/webapp</warSourceDirectory>
                </configuration>
            </plugin>
        </plugins>
    </build>

</project>
