# Day 24 – Introduction to Flask

**Date:** 29 July 2026

---

## Overview

The twenty-fourth day of the Agentic AI Training focused on **Flask**, a lightweight and flexible Python web framework used for developing web applications and APIs. The session introduced the fundamentals of Flask and explained how Python can be used to create backend applications. We explored how a Flask application is structured, how requests are received and processed, how routes connect URLs to Python functions, and how responses are returned to users. The session provided a foundation for developing backend services that can later be connected with databases, frontend interfaces, and AI-powered applications.

---

## Learning Highlights

### Topics Covered

* Introduction to Flask
* Python Web Frameworks
* Flask Application Structure
* Flask Installation and Setup
* Creating a Flask Application
* Routes and URL Mapping
* HTTP Requests and Responses
* GET and POST Methods
* Request Handling
* Returning Responses
* Running a Flask Development Server
* Flask and API Development

---

## 1. Introduction to Flask

* Learned what **Flask** is and why it is used in Python development.
* Understood that Flask is a lightweight web framework that helps developers build web applications and backend services.
* Explored how Flask provides the basic tools required for handling web requests and generating responses.
* Discussed why Flask is useful for developing simple applications as well as scalable backend services.

---

## 2. Flask Setup

* Learned how to install Flask in a Python environment.
* Understood the importance of using a **Virtual Environment** for managing Flask and other project dependencies.
* Explored the basic structure required to start a Flask project.
* Learned how to run a Flask application locally and access it through a web browser.

---

## 3. Creating a Flask Application

* Learned how to create the basic Flask application object.
* Understood how the Flask application acts as the central component that receives and processes incoming requests.
* Explored the basic execution flow of a Flask application.
* Learned how the development server helps test the application locally.

---

## 4. Routes and URL Mapping

* Learned about **routes**, one of the fundamental concepts in Flask.
* Understood how a route connects a specific URL to a Python function.
* Learned how different URLs can perform different operations within an application.
* Explored how route decorators are used to define URL endpoints.

For example:

```python
@app.route("/")
def home():
    return "Hello, World!"
```

Here, the `/` route is connected to the `home()` function.

---

## 5. HTTP Requests and Responses

* Learned how browsers and applications communicate with servers using **HTTP requests**.
* Understood that a client sends a request to the Flask server, which processes it and sends back a response.
* Explored commonly used HTTP methods such as:

  * **GET** – Used to retrieve information.
  * **POST** – Used to send or submit information.
* Understood the importance of request-response communication in web applications and APIs.

---

## 6. Handling User Requests

* Learned how Flask can receive and process information sent by users.
* Understood how request data can be accessed and processed within Python functions.
* Discussed how request handling forms the foundation for creating interactive web applications and backend APIs.

---

## 7. Flask as an API Backend

* Explored how Flask can be used to create **REST APIs**.
* Understood how APIs allow different applications and services to communicate with each other.
* Learned that Flask can receive requests, process data using Python logic, interact with databases or other services, and return appropriate responses.
* Discussed how this can be useful for connecting frontend applications with Python-based backend systems.

---

## Practical Understanding

During the session, I gained hands-on understanding of:

* Setting up Flask in a Python environment.
* Creating a basic Flask application.
* Running a Flask development server.
* Creating routes and mapping URLs to functions.
* Understanding HTTP request and response flow.
* Working with GET and POST requests.
* Understanding the role of Flask in API and backend development.

---

## Key Takeaways

* Developed a foundational understanding of Flask.
* Learned how Python can be used to build web applications and backend services.
* Understood Flask's routing mechanism and request-response cycle.
* Learned the basics of GET and POST requests.
* Explored how Flask can be used to build APIs.
* Understood the role of Flask as a backend layer for modern applications.

---

## Reflection

Today's session introduced Flask as an important tool for connecting Python programming with web development. Understanding routes, requests, responses, and APIs helped me see how backend systems communicate with users and other applications. Flask's simplicity and flexibility make it particularly useful for building Python-based APIs and AI application backends. This knowledge will be valuable as I progress toward developing complete Agentic AI applications with frontend interfaces, databases, and intelligent backend services.
