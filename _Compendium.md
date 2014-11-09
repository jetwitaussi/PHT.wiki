Get all IDs related to the user:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $c = $HT->getManagerCompendium();
 echo $c->getLanguageId().':'.$c->getLanguageName().'<br/>';
 echo $c->getTeam(1)->getName().'<br/>';
 echo $c->getCountryName().'<br/>';
 echo $c->getTeam(1)->getRegionName().'<br/>';
 // if user has two teams:
 echo $c->getTeam(2)->getLeagueLevelUnitName().'<br/>';
 // if use is NT coach:
 echo $c->getNationalTeam(1)->getId().':'. $c->getNationalTeam(1)->getName().'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```