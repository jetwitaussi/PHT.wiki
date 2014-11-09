Get players listed on transfer market, perform search with your criteria:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $search = $HT->createNewSearchTransfer();
 $search->setMinAge(20);
 $search->setMaxAge(25.50);
 // you can also set age and days like this:
 // $search->setMaxAge(25);
 // $search->setMaxDays(50);
 $search->setFirstSkill(HTSearchTransferCriteria::SKILL_DEFENDING, 10, 13);
 $search->setSecondSkill(HTSearchTransferCriteria::SKILL_PASSING, 8);
 $search->setMinTSI(20000);
 $result = $HT->searchTransfer($search);
 echo  "Total transfers: ".$result->getTotalResults().'<br/>';
 for($i=1; $i<=$result->getResultNumber(); $i++)
 {
  $p = $result->getResult($i);
  echo $p->getFirstName().' '.$p->getNickName().' '.$p->getLastName();
  echo ' ('.$p->getPlayerId().') : ';
  echo $p->getAskingPrice(HTMoney::France).' > '.$p->getHighestBid(HTMoney::France);
  echo ' by '.$p->getBidderTeamName().'<br/>';
 }
 // when you have performed a search you can update criteria
 // and search without setting again all criteria:
 $search->setPageIndex(3);
 $search->setMinDays(50);
 $result = $HT->searchTransfer($search);
 // ... let's echo transfer listed players
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```