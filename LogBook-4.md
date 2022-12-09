# CO550 LogBook 4 (20%)
## Question 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

Scaffolding is a code generation framework for ASP.NET Web applications. It is useful as it reduces the time taken to produce repetitive code across projects that can interact with data models. The reduction is development time will also reduce costs associated with development in the real world. 

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-6.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[[Contoso Razor](https://github.com/JRL97/ContosoRazor/tree/master/ContosoRazor)] 
![Razor Student Enrollment](https://github.com/JRL97/ContosoRazor/blob/master/Images/Enrollment%20Data%20Displayed%20for%20Students.PNG)

  
[[MVC Contoso](https://github.com/JRL97/MVCContosoUniversity/tree/master/MVCContosoUniversity)] 
![MVC Student Enrollment](https://github.com/JRL97/ContosoRazor/blob/master/Images/Enrolled%20Data%20MVC.PNG)

## Question 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.  
Overposting is an attack that is used to set values on a server that a developer did not anticipate. It occurs when a malicious actor uses their access to a class through an applications proper use to access properties that cannot be accessed by general users, allowing an individual to set values that may compromise the security of an application. There are multiple ways to protect against Overposting or a Mass attack using a base class and allowing classes to inherit properties makes Overposting attacks harder as it uses different models for model binding and for view generation. An alternative form of protection is to use BindAttribute on the action method.

## Task 4 (20 marks) – Sort and Filter

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[[Contoso Razor](https://github.com/JRL97/ContosoRazor/tree/master/ContosoRazor)]   
![Razor Column Sorting] (https://github.com/JRL97/ContosoRazor/blob/master/Images/Column%20Sorting.PNG)  
![Filter by Name] (https://github.com/JRL97/ContosoRazor/blob/master/Images/Filter%20by%20name.PNG)  
![Paging, Sorting and Filtering] (https://github.com/JRL97/ContosoRazor/blob/master/Images/Paging%2C%20Sorting%20and%20Filtering.PNG)  
![Student Statistic Page] (https://github.com/JRL97/ContosoRazor/blob/master/Images/Student%20Statistic%20Page.PNG)

## Task 5 (20 marks) – Tutorial Work

[Complete the steps outlined on the ASP.NET Razor Pages tutorial – Part 4:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/migrations?view=aspnetcore-6.0&tabs=visual-studio)

•	Migrations
•	Create a complex data model

Provide evidence of the following in the form of screenshots:

Migrations:
-	Database successfully dropped
-	Initial migration successfully created  

![Drop Database] (https://github.com/JRL97/ContosoRazor/blob/master/Images/MVC%20Drop%20Database2.PNG)  
![Initial Create] (https://github.com/JRL97/ContosoRazor/blob/master/Images/MVC%20InitialCreate.PNG) 

[Complex Data Models Part 5:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/complex-data-model?view=aspnetcore-6.0&tabs=visual-studio)      
-	Demonstrate the addition of data annotations on the model  
  
![Data Annotations] (https://github.com/JRL97/ContosoRazor/blob/master/Images/Data%20Annotations.PNG)   
  

-	Show that times are no longer visible on the Student listings for “Enrollment date”
-	Show client-side validation working on the Create New Student page
-	Successfully create and apply a new database migration
-	Update existing entities and create all new entities specified in tutorial
-	Seed the database with new data, create a new migration and apply it using the “Drop and Re-create database” approach



