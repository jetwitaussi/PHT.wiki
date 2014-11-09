Let users bid on players, you need "place_bid" scope to be able to do this (ask it during authentication process):
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $teamId = $HT->getTeam()->getTeamId();
 $bid = $HT->placeBid($teamId, 123456789, 200000, HTMoney::France);
 echo $bid->getHighestBid(HTMoney::France).' by '.$bid->getBidderTeamName().'<br/>';
 if($bid->getBidderTeamId() == $teamId) 
 {
  echo "Bid set, for the moment this player is for you :)";
 }
 else
 {
  echo "Someone has just placed an higher bid, you have to raise :(";
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```