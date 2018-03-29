# Session Variables
When starting a game (*startgame.php*), LibreAnswer starts a new session (starts, kills and starts - to ensure that a new session is started) and sets the following variables:
 - username = $_POST['username']
 - packname = selected pack's packname
 - packType = selected pack type
 - lifelines = available lifelines (from attributes)
 - gameStarted = 'true'
 - questionNumber = '1'
 - formAnswer = '1'

Additional variables for 'quiz' type packs:
 - correctUserAnswers = 0

Additional variables for 'test' type packs:
 - userAnswers = str_repeat('0', (questions count in pack)+1)
 - answersSaved = false