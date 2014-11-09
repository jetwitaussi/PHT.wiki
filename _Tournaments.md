Get tables and match list of any tournament:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 // Get tournament matches
 $tournament = $HT->getTournamentMatches(661528);
 for($i=1;$i<=$tournament->getMatchNumber();$i++)
 {
  $match = $tournament->getMatch($i);
  echo $match->getDate().' ('.$match->getId().') : ';
  echo $match->getHomeTeamName().'-'.$match->getAwayTeamName().'<br/>';
 }
 // Get tournament groups
 $tournament  = $HT->getTournamentLeagueTables(661528);
 for($i=1; $i<=$tournament ->getGroupNumber(); $i++)
 {
  $group = $tournament ->getGroup($i);
  echo $group->getTeam(1)->getTeamName()."<br/>";
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```
And get details of a tournament:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $t = $HT->getTournament(661528);
 echo 'Creator ID:'.$t->getCreatorId()."<br/>";
 echo 'Creator:'.$t->getCreatorName()."<br/>";
 echo 'First match date:'.$t->getFirstMatchRoundDate()."<br/>";
 echo 'Next match date:'.$t->getNextMatchRoundDate()."<br/>";
 echo 'Number of groups:'.$t->getGroupNumber()."<br/>";
 echo 'Number of teams:'.$t->getTeamNumber()."<br/>";
 echo 'Logo:'.$t->getLogoUrl()."<br/>";
 echo 'Last round:'.$t->getLastMatchRound()."<br/>";
 echo 'Name:'.$t->getName()."<br/>";
 echo 'ID:'.$t->getTournamentId()."<br/>";
 echo 'Season:'.$t->getSeason()."<br/>";
 echo 'Trophy:'.$t->getTrophy()."<br/>";
 echo 'Type:'.$t->getType()."<br/>";
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```