Retrieve fans informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $fans = $HT->getFans();
 echo $fans->getMembers().' '.$fans->getMood().'<br/>';
 for($i=1; $i<=$fans->getNumberPlayedMatches(); $i++)
 {
  $match = $fans->getPlayedMatch($i);
  echo $match->getHomeTeamName().' '.$match->getHomeGoals().': ';
  echo $match->getAwayGoals().' '.$match->getAwayTeamName().'<br/>';
  echo $match->getId().' '.$match->getAffluence().'<br/>';
 }
 for($i=1; $i<=$fans->getNumberUpcomingMatches(); $i++)
 {
  $match = $fans->getUpcomingMatch($i);
  echo $match->getHomeTeamName().' '.$match->getAwayTeamName().'<br/>';
  echo $match->getType().' '.$match->getDate('d-m-Y').'<br/>';
  echo $match->getFanExpectation().'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}   
```