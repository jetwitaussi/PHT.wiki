To set a match lineup, you have to request set_matchorder scope on user authentication, don't forget it or it won't work at all!
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 // create lineup for a match, if it's youth set a second parameter to 'true'
 $lineup = $HT->createNewLineup(348684292);
 // define your lineup
 $lineup->setGoalkeeper(328122184);
 $lineup->setRightDefender(147767698);
 $lineup->setRightCentralDefender(324013902);
 $lineup->setCentralDefender(0);
 $lineup->setLeftCentralDefender(191104467);
 $lineup->setLeftDefender(323175093);
 $lineup->setRightWinger(0);
 $lineup->setRightMidfield(306862592);
 $lineup->setCentralMidfield(328941488);
 $lineup->setLeftMidfield(0);
 $lineup->setLeftWinger(327715174);
 $lineup->setRightForward(316239456);
 $lineup->setCentralForward(319483477);
 $lineup->setLeftForward(320336675);
 // define captain and set pieces taker
 $lineup->setCaptain(306862592);
 $lineup->setSetpieces(319483477);
 // if you have substitutes
 $lineup->setSubstituteMidfield(18931189);
 // set your tactic, each tactic has a constant defined in the class
 $lineup->setTactic(HTSetLineup::TACTIC_COUNTER_ATTACK);
 // if you want to set orders during match, you got 5 to do
 $sub = $lineup->getSubstitution1();
 $sub->setPlayerIn(18931189);
 $sub->setPlayerOut(328941488);
 $sub->setOrderType(HTSetLineup::TYPE_SUBSTITUTION);
 $sub->setMinute(88);
 // second one, same way to define all 5
 $sub = $lineup->getSubstitution2();
 $sub->setPlayerIn(147767698);
 $sub->setPlayerOut(323175093);
 $sub->setMinute(60);
 $sub->setOrderType(HTSetLineup::TYPE_SWAP);
 // check if your lineup has errors, those errors are handled by pht
 if(!$lineup->hasError())
 {
  // send lineup to HT!
  $result = $HT->sendLineup($lineup);
  // if HT reject your lineup, you can know the reason
  if(!$result->ordersSet())
  {
   echo $result->getReason();
  }
 }
 else
 {
  // PHT checks your lineup (there are more checks than HT does!),
  // and you can know exactly what's wrong.
  // each error code has a constant in the class, easy to understand
  for($i=1; $i<=$lineup->getErrorsNumber(); $i++)
  {
   $e = $lineup->getError($i);
   echo $e->getCode() . ': ' . $e->getMessage() . '<br/>';
  }
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```