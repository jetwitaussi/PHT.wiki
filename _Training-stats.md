Retrieve training statistics informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $training = $HT->getTrainingStats();
 for($i=1; $i<=$training->getNumberTrainingType(); $i++)
 {
  $type = $training->getTrainingType($i);
  echo 'Type: ' . $type->getType() . '<br/>';
  echo 'Number of teams: ' . $type->getNumberOfTeams() . '<br/>';
  echo 'Percentage: ' . $type->getPercentageOfTeams() . '<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```