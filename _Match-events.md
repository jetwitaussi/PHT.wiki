Retrieve match events informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $matches = $HT->getSeniorTeamMatches();
 $id = $matches->getLastMatch()->getId();
 $match = $HT->getSeniorMatchDetails($id);
 for($i=1; $i<=$match->getEventNumber(); $i++)
 {
  $event = $match->getEvent($i);
  if($event->hasMoreInfos())
  {
   echo 'Event '.$event->getKey().'<br/>';
   $infos = $event->getInfos();
   $methods = $infos->getMethodsNames();
   foreach ($methods as $method)
   {
    echo $method.': '.$infos->$method().'<br/>';
   }
  }
  else
  {
   echo 'Unknow event '.$event->getKey().'<br/>';
  }
  echo '<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```