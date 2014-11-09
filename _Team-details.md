Retrieve some team informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $team = $HT->getTeam();
 echo $team->getTeamName().' '.$team->getTeamId().'<br/>';
 echo $team->getArenaName().' '.$team->getArenaId().'<br/>';
 if($team->isHtSupporter())
 {
  echo '<img src="'.$team->getDressURI().'"/>';
  echo '<img src="'.$team->getDressAlternateURI().'"/>';
 }
 echo $team->getLanguageName().' '.$team->getLanguageId().'<br/>';
 echo $team->getLeagueName().' '.$team->getLeagueId().'<br/>';
 echo $team->getLeagueLevelName().' '.$team->getLeagueLevelId().'<br/>';
 echo $team->getRegionName().' '.$team->getRegionId().'<br/>';
 echo 'Rank: '.$team->getTeamRank().'<br/>';
 if($team->isBot())
 {
  echo 'Bot since: '.$team->getBotDate('Y-m-d').'<br/>';
 }
 if($team->isInCup())
 {
  echo $team->getCupName().' '.$team->getCupId().'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}   
```