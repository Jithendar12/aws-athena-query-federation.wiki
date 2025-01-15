
# How to Build and Deploy a Connector Using JDK 17

By default, the connectors are built using JDK 11. If you want to build them with JDK 17, follow the steps below.

## Steps to Build and Deploy
Ensure that Java 17 is installed and configured with Maven.
### 1. Build Parent Modules
Before building the connector, you need to compile the parent modules
- athena-federation-sdk
- athena-federation-integ-test
- athena-jdbc (required for JDBC-based connectors).

Run the following Maven command in each of the modules listed above<br>
`mvn clean install`
### 2. Build the Connector
Navigate to the specific connector's directory (e.g., athena-snowflake) and run<br>
`mvn clean install`
### 3. Build the Docker Image
To build the Docker container image with JDK 17, use the docker build command and pass the required arguments. For example, to build the athena-snowflake connector<br>
`docker build --build-arg JAVA_VERSION=17 --build-arg JAVA_TOOL_OPTIONS="--add-opens=java.base/java.nio=ALL-UNNAMED" -t athena-federation-repository-snowflake:2022.47.1 .`<br>
 ### Explanation of Build Arguments
 - --build-arg JAVA_VERSION=17: Specifies the Java version to use in the Docker image.
 - --build-arg JAVA_TOOL_OPTIONS="--add-opens=java.base/java.nio=ALL-UNNAMED": This option opens the internal java.nio package to unnamed modules. This is necessary for libraries like Apache Arrow.
- -t: Tags the built image with a specified name (e.g., athena-federation-repository-snowflake:2022.47.1).

### 4. Log in to AWS ECR
To authenticate Docker to AWS ECR, use the following command to retrieve a login password and log in<br>
`aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 012345678910.dkr.ecr.us-east-1.amazonaws.com`

### 5. Tag the Docker Image
Tag the built Docker image with your AWS ECR repository URL<br>
`docker tag athena-federation-repository-snowflake:2022.47.1 012345678910.dkr.ecr.us-east-1.amazonaws.com/athena-federation-repository-snowflake:2022.47.1`
### 6. Push the Docker Image to AWS ECR
Push the tagged Docker image to your AWS ECR repository<br>
`docker push 012345678910.dkr.ecr.us-east-1.amazonaws.com/athena-federation-repository-snowflake:2022.47.1`
### 7. Package the SAM Application
Package the application using AWS SAM. This step will upload the required Lambda function code to an S3 bucket and create a packaged.yaml file for deployment<br>
`sam package --template-file athena-snowflake.yaml --output-template-file packaged.yaml --s3-bucket athena-spill-bucket --region us-east-1 --image-repository 012345678910.dkr.ecr.us-east-1.amazonaws.com/athena-federation-repository-snowflake:2022.47.1 --force-upload`
### 8. Deploy the SAM Application
Deploy the packaged application using the sam deploy command. The --guided option prompts you with options to configure your application’s deployment settings<br>
`sam deploy --guided –template-file packaged.yaml`

