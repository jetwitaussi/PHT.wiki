Retrieve match orders informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $matchId = $HT->getSeniorTeamMatches()->getNextMatch()->getId();
 $orders = $HT->getSeniorMatchOrders($matchId);
 if($orders->isDataAvailable())
 {
  echo $orders->getHomeTeamName().' '.$orders->getAwayTeamName().'<br/>';
  for($i=1; $i<=$orders->getPlayersNumber(); $i++)
  {
   $player = $orders->getPlayer($i);
   echo $player->getName().' '.$player->getId().'<br/>';
   echo $player->getPosition().' '.$player->getIndividualOrder().'<br/>';
  }
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```