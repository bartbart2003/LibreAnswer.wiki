# AQF Format
**aqf** (**A**nswer **Q**uestions **F**ormat) is a file format used by LibreAnswer for storing question packs.
## Question pack info
The first line contains information about the question pack, like name and author.  
This line is created according to the following format:  
`packname,packDisplayName,type,author,description,language,license,attributes,difficulty(1-5)`  
An example of that line would be:  
`"linux","Linux","standard","bartbart2003","Question pack with questions about Linux.","English","MIT License","fh","4"`  
**Pack type** can be:
- "standard", in which game ends after a wrong answer.
- "quiz", which allows users to continue playing the game after a wrong answer. It also displays your score after the end of the game.
- "test", in which user can freely navigate between questions and change answers. After ending the test, user answers are stored on the server. You can access them from the LibreAnswer Admin panel.

**Pack attributes** are letters that modify the behavior of the gameplay. They can be:
- "f", which enables the 50/50 lifeline
- "h", which enables the hint lifeline
- "b", which enables the usage of random backgrounds from the backgrounds/ folder of the game

So in the example above ("fh"), 2 lifelines are enabled, but backgrounds are disabled.
## Adding questions
The next lines contain questions.  
Question lines are created according to the following format:  
`question,hint,answer1,answer2,answer3,answer4,correctAnswer(1-4),questionType,extraInfo`  
An example of that line would be:  
`"Who created Linux?","He is from Finland","Steve Ballmer","Steve Jobs","Linus Torvalds","Andy Rubin","3","abcd","He was born in 1969."`  
**One line is one question.**  
**Question types**:
- "abcd", in which there is 1 question and 4 answers, one of them is correct.
- "tf", in which there is 1 question and 4 true/false answers. Any amount of them can be correct.

**Extra info** is additional information that will be displayed after the user answers the question. It can contain extra details about the subject of the question. If it's blank, then it won't be displayed at all.
**WARNING: "tf" questions and extra info are not supported in the "test" pack type.**  