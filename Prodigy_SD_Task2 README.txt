Titanic Dataset – EDA (Exploratory Data Analysis)

Objective:

The goal of this task is to perform data cleaning and exploratory data analysis (EDA) on the Titanic dataset to identify patterns and relationships that influenced passenger survival.

Dataset:

We used the train titanic p.txt file which contains passenger information such as:

PassengerId:

Survived (0 = No, 1 = Yes)
Pclass (Ticket Class: 1, 2, 3)
Name, Sex, Age
SibSp (Siblings/Spouses aboard)
Parch (Parents/Children aboard)
Ticket, Fare, Cabin, Embarked

Data Cleaning:

Filled missing Age with the median value
Filled missing Embarked with the most common value
Dropped Cabin column (too many missing values)

EDA Performed:

Survival Count – Total survivors vs non-survivors
Survival by Gender – Comparison of male vs female survival rates
Survival by Passenger Class – First, second, and third class analysis
Age Distribution – Histogram of passenger ages
Correlation Heatmap – Relationships between numerical features (Age, Fare, Pclass, Survived)

Key Insights:

Females had a much higher survival rate than males
1st class passengers had higher chances of survival compared to 2nd and 3rd class
Children (younger passengers) had better survival chances than adults
Higher fare values were associated with higher survival probability

Tools Used:

Python
Pandas
Matplotlib
Seaborn 

Task Completed:

This task fulfills the requirement of data cleaning + exploratory data analysis on the Titanic dataset.