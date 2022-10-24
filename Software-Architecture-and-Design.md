This page describes the software architecture and design according to our current system and current client requirements.

## Client-Server Architecture

Our application represents a client-server architecture. 

## High-level Diagram of architecture

The following diagram shows a high-level overview of our software architecture. It demonstrates how user's interact with the app's user interface, which communicates with the Firebase database to send and retrieve data to display the requested features on the UI.


![High level overview drawio (1)](https://user-images.githubusercontent.com/101238947/187476841-23da90c9-6b8b-43b9-b4a1-727bcf32fad8.png)

# Sprint One 

## 4 + 1 Architectural View Model

Below we describe our system architecture in terms of the viewpoints that comprise the 4+1 Architecture View model.

## Logical View

The logical view supports the functionality (or services) that the system should provide to its users. It includes the decomposition of the system into key abstractions in the form of objects and classes, which make use of inheritance and encapsulation.

The main actors in our system are the users of our application. 

The state diagram below demonstrates how the state of our system changes as events occur throughout the registration and login process. 

![state diagram drawio (3) drawio](https://user-images.githubusercontent.com/101238947/188938971-7e817409-be2a-4a5a-90b6-b21e44ac3f43.png)

The state diagrams below demonstrates how the state of our system changes as events occur throughout the creation of logs and log entries. 

![log creation state drawio](https://user-images.githubusercontent.com/102525140/188964958-6c8867fd-6d30-4f7b-a798-ccf64c57f4d2.png)
![log entry state drawio](https://user-images.githubusercontent.com/102525140/188964972-f957c926-beda-4a69-8eb4-04d25507cf4a.png)


## Deployment View

The development view is concerned with how the software is connected from the programmer's point of view. Independent systems are represented as components in a component diagram, such as the one below. Component diagrams place emphasis on components and how they interface with the rest of the system. 

![component diagram drawio (3)](https://user-images.githubusercontent.com/101238947/189776369-2f0e4249-0c7b-4387-826b-e8ecbd3c6444.png)

The mobile application passes information to several Firebase, Google Cloud, and Firestore interfaces which authenticate and store the provided information. When a user uses our application, they must be authenticated by the operations provided by the Firebase Authentication interface before they can access the app's features. Log creation is currently the main feature of our app; this includes creating a log and the log entries attached to it. The information in each newly created log or log entry is passed to Firestore to be saved and stored. Google Cloud and the Firebase Console are both important interfaces used by Firestore to handle data and logic as requested.

## Process view

Process views provide information on system processes and how they communicate. This includes some non-functional requirements, as the process view is concerned with how the system behaves when running. The following activity diagrams depicts a process view of the system. They depict what actions the Harvest user, Firebase/Firestore and the Android application itself take when the app runs. Activity diagrams are behavioural diagrams. 

### Register and Log in


Our users fill in their details, to be validated and stored by Firebase Authentication. The Harvest app will display login, register and profile user interfaces as required throughout this process.

![Register and Log In Activity diagram drawio](https://user-images.githubusercontent.com/101238947/188878188-ceb97526-9f2d-4de7-8d5e-92fb607a8abb.png)

### Create logs and log entries

Users use the UI to fill in the details of a new log, and when they opt to add the log, the document is saved in Firestore and displayed on the user's profile page.

![Log creation activity diagram drawio (1)](https://user-images.githubusercontent.com/102525140/188965454-176043f7-1c6e-4177-b7ce-e1a1b76d8d8f.png)

## Physical view

The physical view maps software to hardware and is concerned with the physical aspects of the system such as how it is physically distributed and how the distributed parts are physically connected. This view describes the system from the point of view of the system engineer.

The following deployment diagram describes the physical view of our system; it demonstrates how physical android devices map to software components such as Google, Firebase and Firestore.

![deployment diagram drawio (2)](https://user-images.githubusercontent.com/101238947/189776174-9fd70c40-1e20-4178-9380-2dbbf6eabc78.png)

## Scenarios or Use Case view

This view represents the way that roles interact with the system to achieve goals. Use case diagrams, which are behavioural diagrams, are used to represent the use case view. The use case diagram below depicts the goals of our users, which is to add logs and add log entries to those logs. The diagram also depicts the use cases that are required for those base cases to be complete. Registration and login are required for our users to complete their goals, and Firebase authenticates and stores information accordingly.

![use case diagram drawio (1) drawio](https://user-images.githubusercontent.com/101238947/192605810-5d35d1d5-5e06-42d1-b59f-23b041681025.png)

# Sprint Two

## High-level Diagram of architecture

The following diagram shows a high-level overview of our software architecture. It demonstrates how user's interact with the app's user interface, which communicates with the Firebase database to send and retrieve data to display the requested features on the UI. Our system uses Cloud Firestore as a database, and stores information from logs and log entries as provided by the user. It then returns this information on the user's profile. The user can access data about their yields upon request; this data is presented numerically but can also be represented as a bar graph.

![high_level_sprint2 drawio (2)](https://user-images.githubusercontent.com/102525140/192781091-8dd4954b-4be4-40eb-8c7b-0116e662d361.png)

## 4 + 1 Architectural View Model

Below we describe our system architecture in terms of the viewpoints that comprise the 4+1 Architecture View model.

## Logical View

The logical view supports the functionality (or services) that the system should provide to its users. It includes the decomposition of the system into key abstractions in the form of objects and classes, which make use of inheritance and encapsulation.

The main actors in our system are the users of our application. 

The state diagram below demonstrates how the state of our system changes as a user searches for particular produce items to add them to a log entry. This happens in the log entry creation activity of our app.

![WhatsApp Image 2022-09-27 at 11 07 48 PM (2)](https://user-images.githubusercontent.com/102525140/192639723-7e01fee0-0263-4586-bb64-db54464583ce.jpeg)

The state diagrams below demonstrates how the state of our system changes when a user requests to analyse the total yield of a produce item. This happens in the Analytics activity of our app.

![WhatsApp Image 2022-09-27 at 11 07 48 PM (1)](https://user-images.githubusercontent.com/102525140/192639729-05048e16-6d90-4c03-9a47-88a9dc4abae3.jpeg)

The state diagrams below demonstrates how the state of our system changes when a user requests to view a bar graph. This happens in the Analytics activity of our app.

![WhatsApp Image 2022-09-27 at 11 07 46 PM](https://user-images.githubusercontent.com/102525140/192636376-7bd6a3fb-b417-4769-94a1-7cc60b282463.jpeg)


## Deployment View

The development view is concerned with how the software is connected from the programmer's point of view. Independent systems are represented as components in a component diagram, such as the one below. Component diagrams place emphasis on components and how they interface with the rest of the system. 

![component sprint 2 drawio](https://user-images.githubusercontent.com/101238947/192603709-ecdc2a79-cbcf-4b72-a3a7-7bcc4ab2fa6c.png)

The mobile application passes information to several Firebase, Google Cloud, and Firestore interfaces which authenticate and store the provided information. When a user uses our application, they must be authenticated by the operations provided by the Firebase Authentication interface before they can access the app's features. Log creation is currently the main feature of our app; this includes creating a log and the log entries attached to it. The information in each newly created log or log entry is passed to Firestore to be saved and stored. Google Cloud and the Firebase Console are both important interfaces used by Firestore to handle data and logic as requested. The analytics component of our application requests data from Cloud Firestore to present this to the user.

## Process view

Process views provide information on system processes and how they communicate. This includes some non-functional requirements, as the process view is concerned with how the system behaves when running. The following activity diagrams depicts a process view of the system. They depict what actions the Harvest user, Firebase/Firestore and the Android application itself take when the app runs. Activity diagrams are behavioural diagrams. 

**Display logs and total yield**

The activity diagram below depicts the activities performed by the user, Firebase, and the application itself while a user utilises our app's analytics features. When a user clicks on a produce item from the scrollable list they will be shown their total yield for the selected produce. They can then choose to select a different produce item or to view the bar graph of their yield for the selected produce item.

![WhatsApp Image 2022-09-27 at 11 07 48 PM](https://user-images.githubusercontent.com/102525140/192638761-18c2a47e-c5fc-4f1b-a6e9-5dda87c01e06.jpeg)

## Physical view

The physical view maps software to hardware and is concerned with the physical aspects of the system such as how it is physically distributed and how the distributed parts are physically connected. This view describes the system from the point of view of the system engineer.

The following deployment diagram describes the physical view of our system; it demonstrates how physical android devices map to software components such as Google, Firebase and Firestore. Our app artifacts include logs, log entries, and an analytics artifact.

![sprint 2 deployment drawio (1)](https://user-images.githubusercontent.com/101238947/192793281-a34d8f89-3523-4478-859f-3922b8b9d849.png)


## Scenarios or Use Case view

This view represents the way that roles interact with the system to achieve goals. Use case diagrams, which are behavioural diagrams, are used to represent the use case view. The use case diagram below depicts the goals of our users, as well as the use cases that are required for those base cases to be complete. This sprint handled a new way for users to search for produce items to add to their logs, as well as presenting yields numerically and graphically.

![use case diagram drawio (4)](https://user-images.githubusercontent.com/101238947/192606476-78c2d8da-ee50-43c8-adc5-3713546c6404.png)

# Sprint Three

## High-level Diagram of architecture

The following diagram shows a high-level overview of our software architecture. It demonstrates how users interact with the app's user interface, which communicates with the Cloud Firestore database to store user information and retrieve user data upon a user's request. In this sprint, we implemented a more detailed way for our users to retrieve log entry data from the database; they can now filter their queries based on the category (e.g. supertype), an item from that category (e.g. fruit), and a time period. This information is displayed as log entries. The user's total yield of a specific food item can also be displayed on a pie chart upon request.

![High level overview sprint 3 drawio](https://user-images.githubusercontent.com/101238947/194895090-a0315fa5-ce41-4a46-8c72-5b41e94906e0.png)

## 4 + 1 Architectural View Model

Below we describe our system architecture in terms of the viewpoints that comprise the 4+1 Architecture View model.

## Logical View

The logical view supports the functionality (or services) that the system should provide to its users. It includes the decomposition of the system into key abstractions in the form of objects and classes, which make use of inheritance and encapsulation.

The main actors in our system are the users of our application. 

The state diagram below demonstrates how the state of our system changes as a user selects the criteria for the log entries they would like to analyse, and these filtered log entries are then displayed. This takes place in the log analytics activity of our application.

![State diagram Sprint 3 log filtering drawio](https://user-images.githubusercontent.com/101238947/195061714-d980f240-143d-47e2-9a60-963b3e182346.png)

The state diagram below demonstrates how the state of our system changes when a user requests to analyse the total yield of a produce item and display it on a pie chart. This also happens in the log analytics activity of our app.

![State diagram sprint 3 pie chart drawio (1)](https://user-images.githubusercontent.com/101238947/195072035-1d45b153-e913-4115-8ea8-5d70954db9e8.png)


## Deployment View

The development view is concerned with how the software is connected from the programmer's point of view. Independent systems are represented as components in a component diagram, such as the one below. Component diagrams place emphasis on components and how they interface with the rest of the system. 

![component sprint 2 drawio](https://user-images.githubusercontent.com/101238947/192603709-ecdc2a79-cbcf-4b72-a3a7-7bcc4ab2fa6c.png)

The mobile application comprises many components, all with individual responsibilities and functionality. A user must be authenticated by Firebase Authentication before they can access the app's features. After that, users may create logs and log entries; the information in each newly created log or log entry is passed to Firestore to be saved and stored. Firestore uses the interfaces provided by the Firebase Console and Google Cloud to handle requests and data. Users can also use the analytics component of our application to retrieve certain data about their logs from Firestore and display it in the application in numerical and graphical formats.

## Process view

Process views provide information on system processes and how they communicate. This includes some non-functional requirements, as the process view is concerned with how the system behaves when running. The following activity diagrams depicts a process view of the system. They depict what actions the Harvest user, Firebase/Firestore and the Android application itself take when the app runs. Activity diagrams are behavioural diagrams. 

**Display logs and total yield**

The activity diagram below depicts the activities performed by the user, Firestore, and the application itself while a user utilises our app's analytics features. When a user selects a category, category item, and time period from the drop-down lists in the app's UI, their log entry information is filtered by the chosen criteria and the filtered log entries are displayed.

![Activity Sprint 3 entry filtering drawio (1)](https://user-images.githubusercontent.com/101238947/195059645-b021d21e-903e-4321-86bd-d4866aa0d327.png)

The activity diagram below depicts the pie chart functionality. When a user selects a specific food item, they can choose to represent the total yield for this item as a pie chart.

![Activity sprint 3 pie chart drawio](https://user-images.githubusercontent.com/101238947/194720227-910aba50-c2a8-4bf6-b0ea-2bedb7492eae.png)


## Physical view

The physical view maps software to hardware and is concerned with the physical aspects of the system such as how it is physically distributed and how the distributed parts are physically connected. This view describes the system from the point of view of the system engineer.

The following deployment diagram describes the physical view of our system; it demonstrates how physical android devices map to software components such as Google, Firebase and Firestore. Our app artifacts include logs, log entries, and an analytics artifact.

![sprint 2 deployment drawio (1)](https://user-images.githubusercontent.com/101238947/192793281-a34d8f89-3523-4478-859f-3922b8b9d849.png)


## Scenarios or Use Case view

This view represents the way that roles interact with the system to achieve goals. Use case diagrams, which are behavioural diagrams, are used to represent the use case view. The use case diagram below depicts the goals of our users, as well as the use cases that are required for those base cases to be complete. This sprint handled allowing users to display yield information as a pie chart, and filtering log entries based on category, category item, and time period.

![Use case diagram sprint 3 drawio (3)](https://user-images.githubusercontent.com/101238947/195071414-8490da1c-3eaa-4fb0-a713-29ef22c3d413.png)


# Sprint Four

## High-level Diagram of architecture

The following diagram shows a high-level overview of our software architecture. It demonstrates how users interact with the app's user interface, which communicates with the Cloud Firestore database to store user information and retrieve user data upon a user's request. In this sprint, we implemented a more detailed way for our users to retrieve log entry data from the database; they can now filter their queries based on the category (e.g. supertype), an item from that category (e.g. fruit), and a time period. This information is displayed as log entries. The user's total yield of a specific food item can also be displayed on a pie chart upon request.

![High level overview sprint 3 drawio](https://user-images.githubusercontent.com/101238947/194895090-a0315fa5-ce41-4a46-8c72-5b41e94906e0.png)

## 4 + 1 Architectural View Model

Below we describe our system architecture in terms of the viewpoints that comprise the 4+1 Architecture View model.

## Logical View

The logical view supports the functionality (or services) that the system should provide to its users. The main actors in our system are the users of our application. This sprint focused on the social aspect of our application: more specifically, the implementation of **log sharing**.

The state diagram below demonstrates how the state of our system changes as a user selects a user to invite to a log.

![Sprint 4 state invite a user drawio](https://user-images.githubusercontent.com/101238947/197539943-88921185-b967-44cf-85ef-2f36a4f55441.png)

The state diagram below demonstrates how the state of our system changes when a user views their inbox and accepts or rejects invitations.

![Sprint 4 state diagram accept or reject drawio](https://user-images.githubusercontent.com/101238947/197540029-5e5234d1-2ff1-4152-8e90-e46f0bf85797.png)

Beyond this, while the social aspect adds new features like being able to see log entries that friends in a shared log have added, the states of the system for doing this are quite the same as with regular logs and thus a new state diagram is not required. To refresh on viewing log entries for a log, here is a Sprint One state diagram:

![log entry state drawio](https://user-images.githubusercontent.com/102525140/188964972-f957c926-beda-4a69-8eb4-04d25507cf4a.png)

## Deployment View

The development view is concerned with how the software is connected from the programmer's point of view. Independent systems are represented as components in a component diagram, such as the one below. Component diagrams place emphasis on components and how they interface with the rest of the system. Below is a component diagram for this sprint:

![Sprint 4 component diagram drawio (1)](https://user-images.githubusercontent.com/101238947/197545114-85b1e03e-f31b-4fcc-a7a9-0d6068780d08.png)

The mobile application has several components, all with individual responsibilities and functionality. The components that are related to the Firestore database are as follows: 

* Firebase Console
* Firebase Authentication: A user must be authenticated by Firebase Authentication before they can access the app's features. 
* Firebase Cloud Firestore: Firestore uses the interfaces provided by the Firebase Console and Google Cloud to handle requests and data. Our database information (collections, sub-collections, and documents) are all stored in Firestore.

Within the application itself, components include:

* Users (as authenticated by Firebase Auth)
* Logs: users may create logs and log entries; the information in each newly created log or log entry is passed to Firestore to be saved and stored
* Analytics: Users can retrieve certain data about their logs from Firestore and display it in the application in numerical and graphical formats.
* Social: Users can add friends to logs using user information and invitations that are stored in Firestore

## Process view

Process views provide information on system processes and how they communicate. This includes some non-functional requirements, as the process view is concerned with how the system behaves when running. The following activity diagrams depict what actions the Harvest user, Firebase/Firestore and the Android application itself take when the app runs. Activity diagrams are behavioural diagrams. 

The activity diagram below depicts the process of inviting a user to a log.

![Sprint 4 activity diagram drawio (1)](https://user-images.githubusercontent.com/101238947/197550569-36897c17-10c8-41a5-b0d3-6c55f463624d.png)

The activity diagram below depicts the process of accepting and rejecting invitations.

![Sprint 4 state diagram accept or reject drawio (1)](https://user-images.githubusercontent.com/101238947/197554786-2a46a74c-4459-42f0-ba00-f2a870f99a1f.png)

Viewing logs and log entries for shared logs is the same as viewing this information without shared logs. Therefore, we may revisit this diagram from sprint One:

![Log creation activity diagram drawio (1)](https://user-images.githubusercontent.com/102525140/188965454-176043f7-1c6e-4177-b7ce-e1a1b76d8d8f.png)

## Physical view

The physical view maps software to hardware and is concerned with the physical aspects of the system such as how it is physically distributed and how the distributed parts are physically connected. This view describes the system from the point of view of the system engineer.

The following deployment diagram describes the physical view of our system; it demonstrates how physical android devices map to software components such as Google, Firebase and Firestore. Our app artifacts include logs, log entries, analytics, and social artifacts.

![sprint 2 deployment drawio (2)](https://user-images.githubusercontent.com/101238947/197557326-42d0c3d1-bb53-447f-a3cb-13e5a21368aa.png)

## Scenarios or Use Case view

This view represents the way that roles interact with the system to achieve goals. Use case diagrams, which are behavioural diagrams, are used to represent the use case view. The use case diagram below depicts the goals of our users, as well as the use cases that are required for those base cases to be complete. This sprint handled allowing users to display yield information as a pie chart, and filtering log entries based on category, category item, and time period.

![Sprint 4 use case diagram drawio](https://user-images.githubusercontent.com/101238947/197558884-32733d43-d14e-4b25-a678-c128391791b2.png)
