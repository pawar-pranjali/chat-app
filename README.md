# chat-app
Real-time chat application

#Real-Time Chat Application using Node.js, Express, and Socket.IO Overview

This project is a Real-Time Chat Application built using Node.js, Express.js, Socket.IO, HTML, CSS, and JavaScript. The main goal of this application is to demonstrate real-time, bidirectional communication between multiple users over the web using WebSockets. The application allows users to join a chat session, enter a username, send messages instantly, and receive messages from other connected users without refreshing the page. This project is ideal for beginners and intermediate developers who want to understand how real-time communication works in web applications. It focuses on simplicity, clarity, and practical implementation rather than unnecessary complexity.

# Features

Real-Time Messaging: Messages are delivered instantly using Socket.IO.

Multiple User Support: Multiple users can join the chat at the same time.

Username Prompt: Each user enters a name when joining the chat.

Message Differentiation: Sent and received messages are visually separated using CSS styling.

Auto Scroll: The chat window automatically scrolls to show the latest messages.

Simple and Clean UI: Inspired by popular chat applications for better user experience.

Lightweight & Fast: No database used, keeping the app fast and easy to understand.

# Technologies Used

Frontend: HTML5 – Structure of the chat interface.

CSS3 – Styling and layout of the chat UI.

JavaScript (Vanilla JS) – Client-side logic and Socket.IO integration.

Backend: Node.js – JavaScript runtime environment.

Express.js – Server framework to serve static files and manage routes.

Socket.IO – Enables real-time, event-based communication between client and server.

# How the Application Works

When the server starts, Express serves the static frontend files such as index.html, style.css, and script.js. Once a user opens the application in the browser, they are prompted to enter a username. After entering the name, a WebSocket connection is established between the client and the server using Socket.IO.

Whenever a user sends a message:

The message is emitted from the client using a Socket.IO event.

The server listens for this event and broadcasts the message to all connected users.

Every connected client receives the message instantly and displays it in the chat window.

Messages sent by the current user appear on the right side, while messages from other users appear on the left side, making the conversation easy to follow.

# How the Chat Application Works

This chat application works on the principle of real-time, event-based communication using Socket.IO, which is built on top of WebSockets. Unlike traditional web applications where the client repeatedly requests data from the server, this application maintains a persistent connection that allows instant data transfer between the client and the server.

The working of the application can be explained in the following steps:

Server Initialization
Client Loads the Application
User Identification
Establishing Real-Time Connection
Sending a Message
Message Broadcasting by Server
Receiving and Displaying Messages
User Disconnection

# Steps to Run Your Chat App:
1. Install Dependencies
  Open your terminal in the project folder and run.
  bash
  npm install
2. Start the Server
  Run the following command:
  bash
  npm start
3. Access the App
  Open your browser and go to:
  text
  http://localhost:3000

# OUTPUT: 
https://private-user-images.githubusercontent.com/242904872/540248074-123f26d7-13b5-48d1-aebd-52b8a3001246.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3ODI4MDQwNDAsIm5iZiI6MTc4MjgwMzc0MCwicGF0aCI6Ii8yNDI5MDQ4NzIvNTQwMjQ4MDc0LTEyM2YyNmQ3LTEzYjUtNDhkMS1hZWJkLTUyYjhhMzAwMTI0Ni5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwNjMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDYzMFQwNzE1NDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00M2JhNmZjNTE4YjdmNmUyOTk4Mjg5ZDA4ZTcwOTdhOThjNzRhZDcyMjQ3NjFlOWRhODE3NGQ3YzNhYTMzOThmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.JRVPN3cpqcSs3XFgrXsjQv23qDxAt7pzicLPFf_n8t4
