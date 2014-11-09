Retrieve A team informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $aTeam = $HT->getNationalTeamDetail('3004');
 echo $aTeam->get451Experience().'<br/>';
 echo $aTeam->get433Experience().'<br/>';
 echo $aTeam->getCoachUserName().' '.$aTeam->getCoachUserId().'<br/>';
 echo $aTeam->getLeagueName().' '.$aTeam->getLeagueId().'<br/>';
 echo $aTeam->getSelfConfidence().' '.$aTeam->getTeamSpirit().'<br/>';
 echo $aTeam->getSupportersPopularity().' '.$aTeam->getFanClubSize().'<br/>';
}
catch(HTError $e)
{
 echo $e->getMessage();
}   
```