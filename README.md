# Database Security – Data Security and Data Masking using SecuPi

## About the Project

This project was completed as part of my internship at **QOS Technology Pvt. Ltd.** from **1 June 2026 to 30 June 2026**.

The project focused on **Database Security**, with an emphasis on **data security and data masking using SecuPi**. The main objective was to understand how sensitive database information can be protected while still allowing applications to access the required data.

The project also involved backend development, database connectivity, REST API testing, security-policy testing and troubleshooting of data-masking behaviour.

## Objectives

- Understand the importance of database security.
- Study the concept of data masking.
- Understand the role of SecuPi in data protection.
- Connect a Java/Spring Boot application with a database.
- Work with REST APIs and database operations.
- Test masking policies using API requests.
- Identify and troubleshoot unmasked API responses.
- Understand the importance of the security enforcement layer.

## Technologies Used

- **Java**
- **Spring Boot**
- **JDBC**
- **MySQL / SingleStore**
- **SecuPi**
- **Postman**
- **IntelliJ IDEA**
- **Maven**
- **Git**
- **Databricks**

## System Architecture

```text
Client / API Request
        |
        v
Spring Boot Application
        |
        v
     Java + JDBC
        |
        v
SecuPi Security & Masking Layer
        |
        v
 MySQL / SingleStore Database
        |
        v
Masked / Controlled Response
