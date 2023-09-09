# Bliss Editor

## **Overview**
Our team plans to develop a graphical text editor in C# for USI students. This software would be capable of creating and uploading notes to a shareable cloud database. By enabling this shared feature, USI students can take notes individually through the Bliss Editor app and save those notes in a system similar to Google Docs or Microsoft Word on their personal devices. The text editor will be free of charge, in an app format, and available online or offline.

If the students are willing to pay $5 fee per semester, they will unlock access to all the other student notes in the cloud database for all other classes offered at USI. Students could still take notes online or offline and would have the added feature of exploring others’ notes for the same class or exploring other classes that pique their interests. For our purposes, we will limit the scope of those classes to CS and CIS classes only for simplicity sake. However, the concept could be expanded to include all the classes at USI.  

## **Requirements**
The application will be primarily programmed in C# for the text editor software and SQL for backend development and connection to the cloud server. Selecting an app for our project will allow our users to have their notes supported on a variety of platforms which elevates our user convenience. For our development tools, we have selected Visual Studio 2022, Azure Backend, and Azure App Services. Additionally, we will be referencing the Joplin UI since our goal is to produce a text editor with similar features. In order to keep our team on time for this development process, we will be utilizing Gantt Chart or similar software to allocate tasks and provide an overall breakdown of the development for maximum time efficiency. As mentioned above, our app should be able to run online or offline and will be tested accordingly. Since our team values security, we also plan to have a user authentication service linked to the app in order to maintain our system’s safety and reliability. Finally, we plan on including a payment processing system for the $5 option which will likely reflect PayPal or could be added to their University Bursar account.

* Language: C#, SQL
* Development Tools: Visual Studio 2022; Joplin UI (reference), Azure
* Backend: Azure App Services (https://learn.microsoft.com/en-us/azure/app-service/overview)
* Timeline tracking: Gantt Chart
* The app needs to be able to be used both online and offline.
* The app needs to be able to authenticate users in order to use the cloud service.
* Windows support only (for now).
* Website
* Payment Processing (https://developer.paypal.com/tools/sandbox/accounts/)

## **Feasibility**
It should be very feasible for us to get the basis of our project complete: a text editor and note-sharing service. We will continue to add more services and improvements to the project to expand and bulletproof the design while maintaining a service within our scope that is both user-friendly and comprehensive. To facilitate our goals, we may use Gantt Chart to help schedule our deadlines for development.

All of our group members are well versed in C# through courses and other external exposure, especially in VisualStudio. The idea of the project itself is something we have a genuine desire for as we are university students. Our first-hand experience with college work helps us to keep in mind what the project’s purpose and requirements are.

There are some risks associated with our project idea and design. Storing notes in the cloud through the application could be tricky as we will be learning how to use Azure. This also comes with the possible risk of an overflow of data in the database as notes are added. The design of the project will be done on different machines but using the same software that is accessible on multiple types of devices.
