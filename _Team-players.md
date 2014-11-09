Retrieve team players informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $player = $HT->getPlayer(78126295);
 echo $player->getNextBirthDay('d-m-Y').'<br/>';
 $teamPlayers = $HT->getTeamPlayers();
 echo $teamPlayers->getTeamName().' ('.$teamPlayers->getTeamId().')<br/>';
 for($i=1; $i<=$teamPlayers->getNumberPlayers(); $i++)
 {
  $player = $teamPlayers->getPlayer($i);
  echo $player->getName().' '.$player->getId().'<br/>';
  echo $player->getAge().' years '.$player->getDays().' days'.'<br/>';
  echo $player->getForm().'<br/>';
  echo $player->getSalary(HTMoney::France).'<br/>';
  echo $player->getTsi().'<br/>';
  echo $player->getGoalsInCareer().' '.$player->getGoalsInCup().' ';
  echo $player->getGoalsInLeague().'<br/>';
  echo $player->getInjury().'<br/>';
  echo $player->getCards().'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}   
```