1. [Introduction](#introduction)<br>
  1.1 [Purpose](#purpose)<br>
  1.2 [Scope](#scope)<br>
  1.3 [Intended-Audience](#intended-audience)<br>
  1.4 [References](#references)<br>
2. [Definitions](#definitions)<br>
3. [Conceptual-model-for-Software-Design-Descriptions](#conceptual-model-for-software-design-descriptions)<br>
  3.1 [Software-Design-in-Context](#software-design-in-context)<br>
  3.2 [Software-Design-Descriptions-Within-the-Life-Cycle](#software-design-descriptions-within-the-life-cycle)<br> 
4. [Design-Viewpoints](#design-viewpoints)<br>
  4.1 [Introduction](#introduction)<br>
  4.2 [Context-Viewpoints](#context-viewpoints)<br>
      4.2.1[Use-Case-Description](#use-case-description)<br>
      4.2.2[Use-Case-Diagram](#use-case-diagram)<br>
  4.3 [Logical-Viewpoint](#logical-viewpoint)<br>
      4.3.1[Class-Diagram](#class-diagram)<br>
  4.4 [Dependency-Viewpoint](#dependency-viewpoint)<br>
      4.4.1[System-Architecture](#system-architecture)<br>
  4.5 [Interface-Viewpoint](#interface-viewpoint)<br>
      4.5.1[Textidence-UI](#textidence-ui)<br>
  4.6 [Interaction-Viewpoint](#interaction-viewpoint)<br>
      4.6.1[Sequence-Diagram](#sequence-diagram)<br>
  4.7 [Algorithm-Viewpoint](#algorithm-viewpoint)<br>
      4.7.1[Textidence-Algorithms-and-Computational-Table](#textidence-algorithms-and-computational-table)<br>


# 1. Introduction

## 1.1 Purpose

The purpose of this document is to explain the software design for Textidence. It serves as a foundation for future software design efforts once the app is fully developed. This document covers general descriptions of design components and their interactions, the structural organization of the system, and data and functional structures. These details aid in the creation of use cases, maintenance procedures, and ensure compliance with the requirements specified in the Software Requirements Specification document. 

## 1.2 Scope

This document outlines the high-level requirements for Textidence. It defines the software development for converting text message history to a pdf to be displayed in court. The software will run on any android device. The various design considerations of these stakeholders are represented using Unified Modeling Language (UML) diagrams, following the IEEE 1016 standards.

## 1.3 Intended Audience

This document is aimed for anyone who is interested in how the Textidence app was developed.

## 1.4 References

IEEE. IEEE Std 1016-2009 IEEE Standard for Information Technology – System Design – Software Design Descriptions. IEEE Computer Society, 2009 

# 2. Definitions

| Term                            | Definition                                                                                                                                                                                                                                                                                                                                                                                                                                |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Unified Modeling Language (UML) | A standardized visual modeling language used in software engineering to create diagrams and representations that describe and design systems, including their structure, behavior, and interactions. UML provides a common framework for developers, analysts, and stakeholders to communicate and document the various aspects of a system in a clear and systematic way.                                                                  |
| Use Case Diagram                | A UML diagram depicting how users interact with the system.                                                                                                                                                                                                                                                                                                                                                                                     |
| Class Diagram                   | A UML diagram illustrating the system's structure by displaying classes, their attributes, operations (or methods), and the relationships among them.                                                                                                                                                                                                                                                                                          |
| Sequence Diagram                | A UML diagram representing a group of objects through lifelines and their time-based exchange of messages during interactions.                                                                                                                                                                                                                                                                                                                  |
| IEEE Standard                   | Refers to the International Electric Electronic Engineering Standards 1016.                                                                                                                                                                                                                                                                                                                                                                     |
| SDD                             | An abbreviation for Software Design Description.                                                                                                                                                                                                                                                                                                                                                                                               |
| SRS                             | An abbreviation for Software Requirement Specification.                                                                                                                                                                                                                                                                                                                                                                                        |
| Stakeholders                    | Individuals with an interest in the system who are not system developers.                                                                                                                                                                                                                                                                                                                                                                      |
| StarUML                         | Design tool of UML diagrams.                                                                                                                                                                                                                                                                                                                                                                                                                  |
| IDE                             | An abbreviation for Integrated Development Environment.                                                                                                                                                                                                                                                                                                                                                                                       |
| User                            | An individual desiring to use the system.                                                                                                                                                                                                                                                                                                                                                                                                     |
| User Interface                  | The interface through which the system communicates with the user, gathering necessary information for its operation.                                                                                                                                                                                                                                                                                                                         |


# 3. Conceptual model for Software Design Descriptions 

## 3.1 Software Design in Context 

The design approach for Textidence will follow an object-oriented and modular structure. The system will be developed using Typescript in conjunction with Visual Studios as the integrated development environment (IDE). It is crucial for the system to deliver accurate results promptly ensuring it can respond swiftly and accurately to user needs. This includes efficient user interface and user input recognition. Textidence is intended to be a mobile application compatible with android devices.

## 3.2 Software Design Descriptions Within the Life Cycle 

The development process of this software adheres to the IEEE 1016 standard. The key milestones of this system include requirements analysis, design description analysis, implementation, and final verification and validation. 

# 4. Design Viewpoints

## 4.1 Introduction 
This section introduces various design viewpoints for Textidence, aligning with specific design concerns and design languages. Each viewpoint, including context, logical, dependency, information, patterns, interface, and interaction, is further detailed in the subsequent subsections.

## 4.2 Context Viewpoints

The context viewpoint of Textidence highlights the functionalities offered by a design subject within a defined context. These services encompass functions that delineate the connections, interdependencies, and interactions within Textidence

### 4.2.1  Use Case Description 

If the user pushed the generate pdf button, our goal is to generate a pdf based on the previously selected phone number.<br> 
Scenario:
1. The user selects a number for the selected list
1. Textidence pulls the sms database form the android device
1. Textidence generates a json element
1. Textidence searches through the number in the json element
1. Textidence uses the dynamic html element to create the report
1. Textidence sends the report to the android devices file system

### 4.2.2 Use Case Diagram

![Use Case](https://github.com/jmklamut/TextToPDF/assets/60929205/11ea0371-605f-4be1-9d4d-82886cd2945b)

## 4.3 Logical Viewpoint

The aim of the Logical viewpoint is to provide a comprehensive description of both existing and planned types, presenting them as classes and interfaces along with their static structural relationships. 

### 4.3.1 Class Diagram

![Class Diagram](https://github.com/jmklamut/TextToPDF/assets/60929205/e317e0e7-d4ec-42b6-8141-a4d10f641e52)

## 4.4 Dependency Viewpoint

The Dependency viewpoint defines the connections and interactions between various entities. These connections encompass shared information, the sequence of execution, and the parameters used in interface.

### 4.4.1 System Architecture

![System Arch](https://github.com/jmklamut/TextToPDF/assets/60929205/bad7b21a-3184-4a87-8dd4-11e2c98e0c2a)

## 4.5 Interface Viewpoint

In this section, the internal interface is defined. Textidence will have a user interface.

### 4.5.1 Textidence UI

![Interface](https://github.com/jmklamut/TextToPDF/assets/60929205/2c53ed68-e2e4-401d-bd09-f79f21b9a99b)

## 4.6 Interaction Viewpoint

In this section we will explore the interactions and communication flows within Textidence, addressing how data and control signals are exchanged between different components. 

### 4.6.1 Sequence Diagram

![Seq](https://github.com/jmklamut/TextToPDF/assets/60929205/d8063fda-4dc0-436b-b872-fca107f45d4f)

## 4.7 Algorithm Viewpoint

In this section we will discuss the algorithms and computational processes used within Textidence.

### 4.7.1 Textidence Algorithms and Computational Table

| App                            |                                                      |
|--------------------------------|------------------------------------------------------|
| Function                       | Generates the PDF, displays the phone numbers, and creates the JSON variable by parsing through a database |
| Description                    | Using the DB file received from the Android phone and the number received from the user, generate a PDF |
| Key Inputs                     | DB file, phone number                                   |
| Key Outputs                    | PDF                                                  |
| Side Effects                   | N/A                                                  |
| Condition                      | Action                                               |
| User clicks on button to generate PDF | Generate the PDF and store it in the Android phone   |

| OpenDatabase                            |                                                      |
|--------------------------------|------------------------------------------------------|
| Function                       | Opens a database |
| Description                    | Uses reacts native components to open an database|
| Key Inputs                     ||
| Key Outputs                    | Database File|
| Side Effects                   | N/A                                                  |
| Condition                      | Action                                               |
|N/A|N/A|

