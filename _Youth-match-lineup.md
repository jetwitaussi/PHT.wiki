Retrieve youth match lineup informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $match = $HT->getYouthLineup('15590389', '953619');
 echo $match->getHomeTeamName().' '.$match->getAwayTeamName().'<br/>';
 echo $match->getTeamExperience().'<br/>';
 for($i=1; $i<=$match->getFinalLineup()->getPlayersNumber(); $i++)
 {
  $player = $match->getFinalLineup()->getPlayer($i);
  echo $player->getName().' '.$player->getId().'<br/>';
  echo $player->getPosition().' '.$player->getRatingStars().'<br/>';
  echo $player->getRole().' '.$player->getIndividualOrder().'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```