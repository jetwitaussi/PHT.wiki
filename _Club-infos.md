Retrieve club informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $club = $HT->getClub();
 $staff = $club->getSpecialists();
 echo $staff->getDoctors().':'.$staff->getDoctorsCost().'<br/>';
 echo $staff->getAssistantTrainers().' : '.$staff->getAssistantTrainersCost().'<br/>';
 echo $staff->getPressSpoken().':'.$staff->getPressSpokenCost().'<br/>';
 echo $staff->getTotalCosts().'<br/>';
 $youthSquad = $club->getYouthSquad();
 echo $youthSquad->getYouthLevel().' '.$youthSquad->getInvestment().'<br/>';
 echo 'Promoted this week? '.$youthSquad->hasPromoted().'<br/>';
}
catch(HTError $e)
{
 echo $e->getMessage();
}   
```