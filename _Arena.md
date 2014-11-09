Retrieve arena informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $arena = $HT->getArenaDetails();
 echo 'Region: '.$arena->getRegionName().' ('.$arena->getRegionId().')<br/>';
 $capacity = $arena->getCurrentCapacity();
 echo 'Basic: '.$capacity->getBasic().'<br/>';
 echo 'Roof: '.$capacity->getRoof().'<br/>';
 echo 'Terasse: '.$capacity->getTerraces().'<br/>';
 echo 'VIP: '.$capacity->getVip().'<br/>';
 echo 'Total: '.$capacity->getTotal().'<br/>';
 echo 'Built: '.$capacity->getLastRebuildDate().'<br/>';
 echo 'Expansion: '.$capacity->getExpansionDate().'<br/>';
 if($arena->isFutureCapacityAvailable())
 {
  echo 'Future capacity: '.$arena->getFutureCapacity();
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```