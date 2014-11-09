Retrieve match details informations:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $match = $HT->getSeniorMatchDetails('180332921');
 $homeTeam = $match->getHomeTeam();
 echo $homeTeam->getName().' '.$homeTeam->getId().'<br/>';
 echo $homeTeam->getAttitude().' '.$homeTeam->getFormation().'<br/>';
 echo $homeTeam->getGoals().' '.$homeTeam->getHatStats().'<br/>';
 echo $homeTeam->getMidfieldRating().'<br/>';
 echo $homeTeam->getRightDefenseRating().'<br/>';
 echo $homeTeam->getCentralDefenseRating().'<br/>';
 echo $homeTeam->getLeftDefenseRating().'<br/>';
 echo $homeTeam->getRightAttackRating().'<br/>';
 echo $homeTeam->getCentralAttackRating().'<br/>';
 echo $homeTeam->getLeftAttackRating().'<br/>';
 echo $homeTeam->getTacticType().' '.$homeTeam->getTacticSkill().'<br/>';
 echo $match->getFirstHalfTime().$match->getSecondHalfTime().'<br/>';
 echo $match->getFullText().'<br/>';
 echo $match->getTotalGoals().' '.$match->getTotalCards().'<br/>';
 echo $match->getTotalYellowCards().' '.$match->getTotalRedCards().'<br/>';
 for($i=1; $i<=$match->getTotalYellowCards(); $i++)
 {
  $card = $match->getYellowCard($i);
  echo $card->getMinute().' '.$card->getTeamId().'<br/>';
  echo $card->getPlayerName().' '.$card->getPlayerid().'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```