# Appium Mobile Automation Framework

A scalable and maintainable Mobile Automation Framework built using Appium, Java, TestNG, Maven, and Page Object Model (POM).

This framework is designed for enterprise-level Android & iOS automation testing with reusable utilities, reporting, and CI/CD integration.

---

## Framework Features

✅ Appium Mobile Automation  
✅ Android & iOS Support  
✅ Java + TestNG Framework  
✅ Page Object Model (POM)  
✅ Reusable Utilities  
✅ Gesture Handling  
✅ Allure Reporting  
✅ Screenshot Capture on Failure  
✅ Cross Platform Testing  
✅ CI/CD Ready Framework  
✅ Jenkins Integration  
✅ Docker Support  

---

## Topics Covered

###  Mobile Automation Components
- Driver Initialization
- Desired Capabilities
- Device Configuration

###  Android Automation
- Native App Testing
- Hybrid App Testing

###  iOS Automation
- iOS Device Automation
- Element Interaction

###  Mobile Gestures
- Swipe
- Scroll
- Long Press
- Tap
- Drag & Drop

###  Framework Utilities
- Config Reader
- Driver Factory
- Screenshot Utility
- Wait Utility

###  Reporting
- Allure Reports
- TestNG Reports

###  CI/CD Integration
- Jenkins
- Maven
- Docker

---

## Tech Stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![Appium](https://img.shields.io/badge/Appium-662D91?style=for-the-badge&logo=appium&logoColor=white)
![TestNG](https://img.shields.io/badge/TestNG-red?style=for-the-badge)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

## Project Structure

```bash
src
 ├── main
 │    ├── java
 │    │     ├── base
 │    │     ├── pages
 │    │     ├── utilities
 │    │     ├── factory
 │    │     └── listeners
 │
 ├── test
 │    ├── java
 │    │     ├── tests
 │    │     └── runners
 │
 ├── test-output
 │
 └── pom.xml
```

---

## Run Tests

```bash
mvn clean test
```

### Generate Allure Report

```bash
allure serve allure-results
```

---

## Purpose

This repository is created to:

- Build scalable mobile automation frameworks
- Demonstrate enterprise Appium framework architecture
- Integrate mobile automation with CI/CD pipelines
- Build reusable automation utilities

---

## Future Enhancements

- Cloud Device Testing
- Selenium Grid Integration
- AWS Device Farm
- Parallel Execution
- Hybrid Mobile Framework

---

## Author

Gaurav Kumar  
Senior QA Automation Engineer
