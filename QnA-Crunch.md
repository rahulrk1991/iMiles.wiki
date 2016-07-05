**QnACrunch** provides users the feature to solve Computer Science related questions of all types (MCQ/Descriptive) and of many Categories. Each question has a **difficulty rating (0 < Difficulty Rating <=10)**, and a score proportional to the rating is added to the total score of a user when he solves a question correctly.

The user has an option to filter the questions from a choice of various topics using a filter search bar at the top of the page. To filter questions using category we first need to GET all the categories. We use AngularStrap [TypeAhead](http://mgcrea.github.io/angular-strap/#/typeaheads) to autocomplete on the filter search bar. The endpoint to GET all the categories is below:

`question/category/all/`

These are the Categories supported currently : 

`"Aptitude", "Puzzles", "Quantitative Aptitude", "Speed, Distance & Time", "Mixtures & Allegations", "Average", "Boats & Streams", "Probability", "Mixtures & Allegations", "Mixtures & Allegations", "Time & Work", "Time & Work", "Time & Work", "Train Problems", "Profit & Loss", "Clock Problems", "Height & Distance", "Permutation & Combination", "Number Problems", "Percentage", "Ratio & Proportion", "Qualitative Aptitude", "Data Interpretation", "Data Structures", "Array", "Stack", "Queue", "Linked List", "Tree", "Heap", "Graph", "Matrix", "String", "Algorithm", "Bit Problems", "Hashing", "C", "C++", "Java", "Sorting & Searching"`

When the category(or multiple categories) is selected from the Autocomplete Search Bar (ASB to be used from now on), only the questions belonging to that category/categories is displayed in the space below. This way you can solve questions from categories of your choice.

The questions are of 2 types for now :
* MCQs (Multiple choice questions)
* Descriptive (Questions which don't have choices/have a single long or descriptive answer)

At any time, 10 questions are loaded. When the page is first opened, 10 questions are loaded. Scrolling to the end of the page fires a new call to the questions endpoint which loads the next 10 questions and so on. The endpoint to GET questions is:

``question/question?start=n |  start parameter loads nth to (n+10)th questions.`

Initially we keep n=0, and after 10 questions are exhausted and we hit page bottom, we increment n by 10 and get the next 10 questions and so on.