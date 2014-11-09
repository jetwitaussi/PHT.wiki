Get main labels translated for all supported Hattrick languages:
```
include 'PHT.php';
session_start();
try
{
 $HT = $_SESSION['HT'];
 $lang = $HT->getUserTranslation();
 echo $lang->getLanguageName().'<br/>';
 echo $lang->getFanSeasonExpectation(5).'<,br/>';
 echo $lang->getSkillNameKicker().'<br/>';
 $chinese = $HT->getTranslation(15);
 echo $chinese->getSponsor(3).'<br/>';
 echo $chinese->getTrainingTypesLabel().'<br/>';
 echo $chinese->getTrainingTypes(2).'<br/>';
 }
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```