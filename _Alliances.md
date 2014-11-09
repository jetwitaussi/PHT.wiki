Retrieve alliances informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $feds = $HT->getAlliancesByName('fadas');
 for($i=1; $i<=$feds->getNumberAlliances(); $i++)
 {
  $fed = $feds->getAlliance($i);
  echo $fed->getName().' ('.$fed->getId().')<br/>';
  echo $fed->getDescription().'<br/>';
  $fedDetails = $HT->getAllianceDetails($fed->getId());
  echo $fedDetails->getNumberMembers().'<br/>';
  echo '<br/>';
  echo $fedDetails->getHomepageUrl().'<br/>';
  echo $fedDetails->getCreationDate().'<br/>';
  echo $fedDetails->getNumberAwaitingRequests().'<br/>';
  echo 'User can moderate? '.$fedDetails->userHasRightToModerate().'<br/>';
  echo 'User can edit rules? '.$fedDetails->userHasRightToEditRules().'<br/>';
  echo 'User can send NL? '.$fedDetails->userHasRightToSendNewsLetter().'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}   
```