# Architecture logicielle
Le système se compose de plusieurs logiciels : 

- Le logiciel de test utilisé par les primates non-humains 

- Le logiciel Séquenceur utilisé par les cliniciens 

- Le logiciel embarqué par le système de récompense des primates non-humains 
## UML
### Cas d'utilisation
![Cas d'utilisation](https://user-images.githubusercontent.com/127321751/226290428-348f4d4c-8ce4-439e-b5ba-1dad750ec78d.png)

Le Clinicien utilise le logiciel séquenceur pour définir ou modifier les tests qui seront effectués sur le primate non-humain à travers le logiciel de test.

Si le primate non-humain a correctement répondu au test il reçoit une récompense. 

À la fin de la procédure, le clinicien peut visualiser et exporter les tests depuis le logiciel séquenceur.   
### Diagramme des classes
**Sequencer**: implémente le Séquenceur de test utilisé par le clinicien 

**TestSoftware**: implémente le logiciel de test utilisé par le primate non-humains 

**BDD**: implémente la base de données permettant de stocker les informations partagés par les logiciels 

**Main**: implémente la classe principale du logiciel 

**Test Sequence**: implémente une séquence de test contenant un ou plusieurs tests 

**Test**: implémente un test réalisable par le primate non-humain 

**Reward**: implémente le logiciel embarqué par le système de récompenses 

**Start**: implémente la première phase de la séquence de test 

**Calibration**: implémente la première phase de la séquence de test 

#### Système 1

**5-CSRTT**: implémente le test de mémoire 5-CSRTT  (système 1) 

**DMS**: implémente le test de mémoire DMS (système 1) 

**Recognition**: implémente le test de mémoire de Ro (MURIN) (système 1) 

**RightPlace**: implémente le test de mémoire qui consiste à remettre les image à la bonne place (système 1) 

#### Système 2

**PVT**: implémente le test de mémoire PVT (système 2) 

**SART**: implémente le test de mémoire SART (système 2) 

![Diagramme de classe](https://user-images.githubusercontent.com/127321751/226292075-ba41e5f4-9fed-45a7-a5f3-3b4833b28a10.png)

### Diagramme de séquence
#### Logiciel séquenceur
![séquenceur](https://user-images.githubusercontent.com/127321751/226292635-18b1c61b-d584-437f-a644-cd7c384b25aa.png)
#### Logiciel de test
![logiciel de test](https://user-images.githubusercontent.com/127321751/226292748-420c50ae-8705-4f7e-89e7-1159a6e78e7f.png)


