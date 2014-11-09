Retrieve achievements informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $achs = $HT->getAchievements();
 echo $achs->getMaxPoints().'<br/>';
 for($i=1; $i<=$achs->getNumberAchievements(); $i++)
 {   $ach = $achs->getAchievement($i);
  echo $ach->getDate().'<br/>';
  echo $ach->getText().'<br/>';
  echo $ach->getPoints().'<br/>';
  echo $ach->getNumberOfEvents().'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}   
```