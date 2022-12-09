# CO550 LogBook 3 (20%)

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 6.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-6.0)     

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate

[[INSERT A LINK TO YOUR GITHUB CODE HERE](https://github.com/JRL97/RazorPagesMovie/tree/master/RazorPagesMovie)]
![Three Films Razor Pages](https://github.com/JRL97/RazorPagesMovie/blob/master/Images/Three%20Films%20Razor%20Movies.PNG)

 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 6.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-6.0&tabs=visual-studio)     

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate

[[INSERT A LINK TO YOUR GITHUB CODE HERE](https://github.com/JRL97/MoviesMVC)]
![Three Films MVC](https://github.com/JRL97/MoviesMVC/blob/master/Images/Three%20Films%20MVC%20Movies.PNG)

## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

[ASP.NET Core 6.0 Razor Pages Contoso Tutorial ](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/intro?view=aspnetcore-6.0&tabs=visual-studio)

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[[INSERT A LINK TO YOUR GITHUB CODE HERE](https://github.com/JRL97/ContosoRazor/tree/master/ContosoRazor)]
![Razor Page Seeded Data](https://github.com/JRL97/ContosoRazor/blob/master/Images/Seeded%20Students%20Image.PNG)
![Razor Page Seeded Data Code](https://github.com/JRL97/ContosoRazor/blob/master/Images/Seeding%20the%20database%20code%20Students.PNG)

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

[ASP.NET Core 6.0 MVC Contoso Tutorial](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/intro?view=aspnetcore-6.0)

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[[INSERT A LINK TO YOUR GITHUB CODE HERE](https://github.com/JRL97/MVCContosoUniversity/tree/master/MVCContosoUniversity)]
![MVC Seeded Data Code](https://github.com/JRL97/ContosoRazor/blob/master/Images/MVC%20Contoso%20Seeded%20Data.PNG)


## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

The Entity Framework approach reduces time and costs associated with development as it provides pre-written code that does not have to be started from scratch while allowing developers access to database contents without concerning themselves with the actual columns and tables. 

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
- Model First (creating an ERD Diagram first)
- Code First

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

The Database first approach creates code from the database in the project which becomes the links between the database and the controller. A Model first allows a designer to create a model of their program, including relationship types, then translate it directly into code. An example of this is producing an ERD diagram on visual studio that the application will use to build code. In a Code first approach the application itself is considered before the database it utilises it is predominantly useful in Domain Driven Design. These three approaches differ in how they begin to tackle developing an application.

## Question 7 (2 mark): 

Which of the approaches are we using in the ASP.NET tutorials?

The approach featured in the ASP.NET tutorials is model first as they are provided in the tutorials then the code is based off of them. 