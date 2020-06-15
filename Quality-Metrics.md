Welcome to the Book-a-meal wiki!
# Quality Metrics

The document below highlights quality metrics that will be used to gauge the competency of the student’s performance during the pro-dev period. The hope is that such metrics are pushed to their entire stay in Moringa School

## Testing
* Students are expected to write unit and integration tests for the specific framework they use
* The test coverage for is expected to be at least 50%

## Variables
* Naming of variables should be meaningful and self-descriptive in line with the principle of self-documenting code. For example, it’s studentAge, ageOfStudent, etc is better than “X” or simply “age”
* Letter naming is to be avoided unless used in a common context like for-loops i.e
* As much as possible, following strong typing by providing the type for the variable you have given

## Functions
* Functions should be kept small and compact. Keep it under 50 lines whenever possible
* Naming for functions should be verbs, describe the action to be done by the function. For example: function calculateAverageStudentAge()
* The function name should be self-descriptive in line with self-documenting code
* Functions should do only one thing, whenever possible
* Keep functions that are related or that call each other close together to allow for readability
* Avoid function arguments unless necessary. In the event of arguments, prefer unary functions (takes in one argument) or binary functions (takes in two arguments). Use objects as arguments to minimize the number of arguments
* Whenever possible, avoid side-effects
* Unless using languages like C#, function names should be in camelCase


## Classes
* Class names should be nouns
* Names should be descriptive in line with self-documenting code
* Classes should do only one thing i.e. single-responsibility principle
* As much as possible, make classes follow the SOLID principles:
>     S - Single Responsibility principle
>     O - Open for extension but closed for modification
>     L - Liskov’s Substitution principle
>     I - Interface segregation principle
>     D - Dependency injection principle 
* Prefer deep classes over shallow classes

## Conditional 
* Avoid nested if statements 
* As much as possible, prefer the use of ENUMS, Switch Cases, or PromiseHooks to the use of if statements. If statements lead to tightly coupled code
* If you must use if statements, use negative if statements with returns. For instance, assume we have a check to if use is present in our DB. If they are, we throw an error else we go ahead and register them
		if(user) {
			throw new Error (‘User exists’)
}
registerUser()

## Version control and collaboration
* Commit messages should be kept very descriptive and meaningful e.g. “created user models”, “updated function for calculating user age to accept only one argument”
* Make commits regular, ideally every day
* Each commit should be tied to only one file, making it easier for code-reviews
* Use feature branches and merge requests to update the default branch
* Naming of feature branches should be common across the team. The team can decide on what works for them, but typically the norm is to use ft-feature-name or feature/name
* Other branches such as chores and bug fix should also be standardized across the team. The convention is to use ch-chore-name or chore/name and bg-bug or bug-fix/name

## Write boring code
Boring code:
* is consistent
* is not clever
* is easy to understand
* Makes locating of features and files easy
* Adheres to the principle of least surprise i.e. things do what I assumed they would do
* Takes minimal effort and time to change
* Uses the right tool (paradigm, architecture, language) for the job

## Attendance
Attendance is a must and you must be available on-call/online. You are required to be online before 9.30 AM and at least 10 minutes before a scheduled meeting.

## Code Commits
We will have 2 checkpoints daily for the projects. These checkpoints are the time when code will be committed and people synchronize. At timelines are as such:
* The first checkpoint: 12:30 PM
* The second checkpoint: 5:30 PM
***

Every group member must commit their progress at the above points and all merges will be done from 5:30 PM.




