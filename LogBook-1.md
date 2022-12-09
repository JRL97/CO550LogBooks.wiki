Question 1 (12 marks) – Explain Git
What is it?
What is commit, push and pull
What is clone
What is branching
What is a pull request
What is an Issue


Git is an open-source distributed version control system designed for efficiency and speed that allows a user to organise and share projects of a range of sizes. It allows the full codebase and its history to be accessed.   
Git commit updates and changes a user’s local repository on their system whereas push moves the changes to the remote. The git pull command works in the opposite direction to push and allows a user to download content from a remote repository to their local one. 
The git clone command copies an existing repository into a new directory.   
Branching is the name given to the changing of sections of code to create branches from the original version. This allows developers to fix bugs or add features by diverging from the master branch, essentially acting as a pointer to a section of changes made.   
A pull request in git allows a user to show the changes they have made to a branch within git so that a discussion may be had before anything is added to a master branch.  
An issue in github is used to track work within a github repository, they can be linked to pull requests and automatically close when a pull request merges. This allows a user to keep track of any issues as work is ongoing in git. 


Question 2 (2 marks) – Explain what code “minification” is and why it is useful.  

Code minification is the process of removing all unnecessary characters from a set of code. This minimises the amount of code there is and helps reduce load times and bandwidth use. It typically creates a better user experience as site speed and accessibility improve. 

Question 3 (4 marks) – Explain what Bootstrap is
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?  

The bootstrap grid system is based on a 12-column system. Bootstrap provides a collection of syntax template designs designed to enable responsive development of mobile-first websites. It is an open-source front-end development framework for the creation of websites and web apps. It works on all browsers making it extremely useful for web interface layouts as it can provide consistency throughout a project.  



Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

Building a user registration and login system from scratch would risk protected data being compromised due to potential errors as well as being a time-consuming task for which solutions already exist. Identity framework already exists for user registration and login purposes and can support external login providers such as Facebook and Google. 

Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?
{
    public ActionResult Details(int? id)
}
The question mark means the value of int can be nullable. 

Question 6 (8 marks) – demonstrate your understanding of the following concepts
MVC design pattern and the different roles of Models, Views, and Controllers.
Razor syntax, Using C# mixed with html in your Views/Pages?
The MVVM design pattern used by Razor Pages
Explain Dependancy Injection

MVC is a design that splits an application into a data, presentation, and control section. Models encompasses the data the app should contain while Views dictates how the data should be displayed to the. Controllers are the bridge between the Model and View, they update the Model and View according to user inputs. 
Razor utilises C#, HTML and Razor Markup to embed .NET based code into webpages. Razor uses the @ symbol to move between HTML and C#, evaluates C# expressions before rendering them in the HTML output. 
The MVVM (Model, View, ViewModel) pattern is a software design pattern that is structured to separate program logic and user interface controls. It is applied to applications where the presentation and model share the same layer and automatically updates the view to reflect changes to the underlying model. 
Dependency Injection provides and object with the objects that it needs instead of having to construct it themselves. This renders a class independent of its dependencies as they are added. 
