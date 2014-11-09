Get detail of any ladder:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $ladder = $HT->getLadder(1255256);
 echo $l->getKingTeamName().' '.$l->getKingDate('d/m/Y').'<br/>';
 for($i=1; $i<$l->getTeamNumber(); $i++) 
 {
  $team = $ladder->getTeam($i);
  echo $team->getId().' : '.$team->getName();
  echo ' # '.$team->getWonNumber().'/'.$team->getLostNumber().'<br/>';
 } 
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```
And get ladders team currently playing:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $teamladders = $HT->getTeamLadders(1141508);
 for($i=1; $i<=$teamladders->getLadderNumber(); $i++)
 {
  $ladder = $teamladders->getLadder($i);
  echo $ladder->getId().': '.$ladder->getName();
  echo ' > '.$ladder->getNextMatchDate().'<br/>'; 
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```