Retrieve search informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $result = $HT->searchTeamByName('CPAM');
 echo $result->getResultNumber().'<br/>';
 for($i=1; $i<=$result->getResultNumber(); $i++)
 {
  echo $result->getResult($i)->getId().' '.$result->getResult($i)->getValue().'<br/>';
 }
 $result = $HT->searchSerieByName('V.1');
 for($i=1; $i<=$result->getResultNumber(); $i++)
 {
  echo $result->getResult($i)->getId().' '.$result->getResult($i)->getValue().'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}   
```