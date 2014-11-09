Retrieve training informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $training = $HT->getTraining();
 echo $training->getTrainerName().' '.$training->getTrainerId().'<br/>';
 echo $training->getTrainingLevel().' '.$training->getTrainingType().'<br/>';
 echo $training->getTrainerArrivalDate('d-m-Y').'<br/>';
 echo '343: '.$training->get343Experience().'<br/>';
 echo '352: '.$training->get352Experience().'<br/>';
 echo $training->getTrainingLevel().' '.$training->getStaminaTrainingPart().'<br/>';
 echo $training->getSelfConfidence().'<br/>';
 echo $training->getTeamSpirit().'<br/>';
}
catch(HTError $e)
{
 echo $e->getMessage();
}   
```