# main.php
There are two files called *main.php* in LibreAnswer. First one is located in the private/ folder and the second one is located in the admin/private folder. The purpose of these files is to provide classes and functions for doing things that may be used multiple times in the code, such as connecting to the database or getting correct answers of a question. Only some of the most essential classes and functions will be presented in this document.

## Including main.php file
The following code is recommended for including the main.php file:    
`require_once 'main.php';`

## Connecting to the database
To connect to the database, you should use the class *databaseConnector* with the function *connectToDatabase*, as shown in the example below:  
`$dbConnector = new databaseConnector();`    
`$dbConnector->connectToDatabase();`  
You can then use the class variable *conn*, for example:  
`$query = "SELECT * FROM packlist WHERE packType='test'";`    
`$results = $dbConnector->conn->query($query);`

## Getting a question
Example code:  
`$queManager = new questionsManager();`    
`$row = $queManager->getQuestion('geography', 5);`    
`echo $row['question'];`