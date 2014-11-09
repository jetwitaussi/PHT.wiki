Retrieve flags informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $team = $HT->getTeamFlags();
 for($i=1; $i<=$team->getNumberFlagsHome(); $i++)
 {
  $flag = $team->getFlagHome($i);
  echo $i.'. '.$flag->getLeagueName().' ';
  echo $flag->getLeagueId().' '.$flag->getCountryCode().'<br/>';
 }
 for($i=1; $i<=$team->getNumberFlagsAway(); $i++)
 {
  $flag = $team->getFlagAway($i);
  echo $i.'. '.$flag->getLeagueName().' ';
  echo $flag->getLeagueId().' '.$flag->getCountryCode().'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```