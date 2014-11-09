Retrieve player informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $player = $HT->getPlayer('122602110');
 echo $player->getName().'<br/>';
 echo $player->getAge().' '.$player->getDays().'<br/>';
 echo $player->getTsi().' '.$player->getSalary(HTMoney::Argentina).'<br/>';
 echo $player->getForm().'<br/>';
 if($player->isSkillsAvailable())
 {
  echo $player->getStamina().'<br/>';
  echo $player->getKeeper().'<br/>';
  echo $player->getPassing().'<br/>';
  echo $player->getDefender().'<br/>';
  echo $player->getPlaymaker().'<br/>';
  echo $player->getWinger().'<br/>';
  echo $player->getScorer().'<br/>';
  echo $player->getSetPieces().'<br/>';
  echo $player->getLeadership().' '.$player->getExperience().'<br/>';
  echo $player->getACaps().'<br/>';
  echo $player->getSpeciality().'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
} 
```