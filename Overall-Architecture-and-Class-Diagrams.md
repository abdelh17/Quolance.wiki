# Overall Architecture and Class Diagrams

## Table of Contents
1. [Introduction](#introduction)
2. [Domain Model](#domain-model)
3. [Class Diagram](#class-diagram)
4. [Overall Architecture Design](#overall-architecture-design)
5. [Conclusion](#conclusion)

---

## Introduction

This document outlines the key design elements for the Quolance freelancing platform project. The platform connects **clients** (companies or individuals looking to hire) and **freelancers** (users offering services), with a focus on **intelligent project matching**, **real-time communication**, and **machine learning-based profile optimization**. The design work includes the **Domain Model**, **Class Diagram**, and **Overall Architecture Design**, each of which provides a detailed perspective on the structure and flow of the system.

---

## Domain Model

The **Domain Model** captures the core entities and relationships within the system, defining how various users and components interact. The main entities include **Clients**, **Freelancers**, **Projects**, **Applications**, **Chats**, and **Notifications**. Each entity has its own set of attributes and responsibilities, and the model defines how they are related.

- **Clients** post projects and interact with freelancers.
- **Freelancers** apply to projects and communicate with clients.
- **Applications** represent submissions from freelancers to projects.
- **Chats** enable communication between clients and freelancers.
- **Notifications** keep users updated about changes and activities on the platform.

The **Domain Model** sets the foundation for the system by organizing these entities and their interactions in a way that supports seamless collaboration between users.

**Domain Model Diagram**:
![Copy of System Architecture Diagrams-Domain Model drawio](https://github.com/user-attachments/assets/ac261ff8-2bb2-4624-bd0c-9b32a35d5128)

---


## Class Diagram

The **Class Diagram** provides a detailed look at the structure of the system by outlining the classes, their attributes, and methods. It translates the entities from the Domain Model into concrete classes that represent the system's internal functionality.

### Key classes include:
- **Client**: Represents users who post projects and hire freelancers.
- **Freelancer**: Represents users who offer services and apply to projects.
- **Project**: Represents the posted work with specific requirements and details.
- **Application**: Links freelancers and projects, capturing submissions and proposals.
- **Chat**: Facilitates communication between clients and freelancers for each project.
- **NotificationManager**: Handles the delivery of notifications, subscription management, and notifying users of important events.

Each class encapsulates the logic and data required for the system to function. The **Class Diagram** also shows relationships between these classes, including associations like **Project** having multiple **Applications** or **Clients** having multiple **Projects**.

**Class Diagram**:
![Copy of System Architecture Diagrams-Class Diagram drawio](https://github.com/user-attachments/assets/00e833b4-954f-4510-91c4-a3e0875ac294)


---

## Overall Architecture Design

The **Overall Architecture Design** outlines the high-level structure of the freelancing platform. It breaks down the system into key components and explains how they interact to achieve the platform's core functionality.

### Key Components:
- **Frontend**: The user interface, where clients and freelancers interact with the platform (post projects, apply for projects, chat, etc.).
- **Backend**: The core of the platform's business logic. It processes user requests, handles project and application management, and interacts with external services (e.g., notification systems).
- **Database**: Stores persistent data such as user profiles, projects, applications, chat logs, and notifications.
- **Machine Learning Model**: The model analyzes profiles, provides dynamic project recommendations, and helps match freelancers with projects based on skills and past performance.
- **External Services**: Includes third-party services like **Single Sign On (SSO)**, **Email Services**, and **Conversational Chatbots**.

### Data Flow:
1. **Clients** and **Freelancers** interact with the platform through the **Frontend**, submitting requests for actions like project creation, application submission, and messaging.
2. The **Backend** processes these requests, communicates with the **Database** to retrieve or store relevant data, and interacts with the **Machine Learning Model** for intelligent matching, and recommandations.


This architecture ensures a scalable and efficient system where users can seamlessly collaborate, communicate, and manage their work.

**Architecture Diagram**:
![Copy of System Architecture Diagrams-Architecture Diagram drawio](https://github.com/user-attachments/assets/c681f3ad-c613-4cac-9b54-c5bae9a956ec)


---

## Conclusion

The **Domain Model**, **Class Diagram**, and **Overall Architecture Design** collectively define the freelancing platform's structure and functionality. These design elements ensure that the system can handle core activities like project posting, application management, real-time chat, and intelligent matching. Together, they form a robust foundation for the development and operation of the platform, ensuring a smooth and efficient user experience.
