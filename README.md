# My Spring Boot Application

This is a simple Spring Boot application that demonstrates the basic structure and functionality of a Spring Boot project.

## Project Structure

```
my-springboot-app
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── example
│   │   │           └── demo
│   │   │               ├── DemoApplication.java
│   │   │               └── controller
│   │   │                   └── HelloController.java
│   │   └── resources
│   │       ├── application.properties
│   │       └── static
│   └── test
│       └── java
│           └── com
│               └── example
│                   └── demo
│                       └── DemoApplicationTests.java
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
├── gradle
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── .gitignore
└── README.md
```

## Setup Instructions

1. **Clone the repository:**
   ```
   git clone <repository-url>
   cd my-springboot-app
   ```

2. **Build the project:**
   ```
   ./gradlew build
   ```

3. **Run the application:**
   ```
   ./gradlew bootRun
   ```

4. **Access the application:**
   Open your browser and go to `http://localhost:8080/hello` to see the greeting message.

## Usage

This application includes a simple REST controller that responds to GET requests at the `/hello` endpoint. You can modify the `HelloController.java` file to change the greeting message.

## Dependencies

This project uses Spring Boot and other necessary dependencies defined in the `build.gradle` file.

## Testing

To run the tests, use the following command:
```
./gradlew test
```

## License

This project is licensed under the MIT License.