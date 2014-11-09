See how to manage live system and get events for your matches:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 // add a match to the live, want a youth match? set a second parameter to true
 $HT->addLiveMatch(348588055);
 // save your PHT object to the session
 $_SESSION['HT'] = $HT;
}
catch(HTError $e)
{
 echo $e->getMessage();
}
// on another page, or the same, depending how your code is built
// I separate things because you don't need to add match each time you refresh the page
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 // Get live object
 // PHT manage all requests for viewNew and viewAll action, as index for last events
 // if you want to force viewAll, set a parameter to true in getLive() function
 // if you want to get starting lineup, set a second parameter to true in getLive() function
 $live = $HT->getLive();
 // This checks if new events are available for all matches in your live
 if($live->getMatchNumber())
 {
  // Parse all matches and display new events
  for($m=1; $m<=$live->getMatchNumber(); $m++)
  {
   $match = $live->getMatch($m);
   echo $match->getHomeTeamName() . ' - ' . $match->getAwayTeamName() . ' (' . $match->getId() . ')<br/>';
   for($i=1; $i<=$match->getEventNumber(); $i++)
   {
    echo $live->getMatch($m)->getEvent($i)->getText() . '<br/>';
   }
  }
 }
 // Don't forget to save PHT object or next refresh won't remember what you requested before :)
 $_SESSION['HT'] = $HT;
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```