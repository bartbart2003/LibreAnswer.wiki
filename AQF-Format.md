# LibreAnswer for Creators
## AQF Format
**aqf** (**A**nswer **Q**uestions **F**ormat) is a file format used by LibreAnswer for storing question packs.
## Question pack info
The first line contains information about the question pack, like name and author.  
This line is created according to the following format:  
`packname,packDisplayName,type,author,description,language,license,attributes,difficulty(1-5)`  
An example of that line would be:  
`"linux","Linux","standard","bartbart2003","Question pack with questions about Linux.","English","MIT License","fh","4"`  
## Adding questions
The next lines contain questions.  
Question lines are created according to the following format:  
`question,hint,answer1,answer2,answer3,answer4,correctAnswer(1-4),questionType,extraInfo`  
An example of that line would be:  
`"Who created Linux?","He is from Finland","Steve Ballmer","Steve Jobs","Linus Torvalds","Andy Rubin","3","abcd","He was born in 1969."`  
**One line is one question.**