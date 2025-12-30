🍀 Spring Boot Greeting

Simple Spring Boot MVC project that includes a web page built with Spring MVC and Thymeleaf.

The application receives a parameter from the request and displays it inside the view using Thymeleaf.

---------

🚀 Tech Stack

I. Java  
II. Spring Boot  
III. Spring MVC  
IV. Thymeleaf  
V. Maven  

-------------

📌 Project Purpose

1. Demonstrate the use of @Controller
2. Handle request parameters with @RequestParam
3. Use Thymeleaf templates together with Model
4. Return a view through an API endpoint (/greeting)

----------------

🔗 API Endpoint

GET - /greeting

Accepts an optional parameter from the user and shows it on the page.

Example:

/greeting?name=Rauf

Default parameter value is "World"

-- USAGE --

/greeting?name=Rauf

Result - Hello, Rauf!

<img width="1620" height="722" alt="Screenshot" src="https://raw.githubusercontent.com/Itsrauff/JavaProgramming_lab2/master/image.png" />

/greeting?name=

Result - Hello, World!

<img width="810" height="518" alt="Screenshot" src="https://raw.githubusercontent.com/Itsrauff/JavaProgramming_lab2/master/image2.png" />

-------------------------------------

🧑🏻‍💻 How to Use

- Clone the repository:

git clone <https://github.com/Itsrauff/JavaProgramming_lab2>
