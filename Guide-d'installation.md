# avrdude_py
**avrdude_py** est petit projet permettant d'appeler, lors du téléchargement par Firefox d'un fichier HEX, l'utilitaire avrdude permettant de flasher un Arduino Uno ou un Arduino Nano. Le fichier binaire téléchargé en format HEX est le fichier uploader dans le contrôleur.

Pour que le chargement automatique fonctionne, il faut utiliser et configurer le fureteur Firefox qui permet de spécifier le programme à exécuter sur réception d'un fichier de type MIME particulier.  

## Type MIME

Les types MIME offerts sont : 
* application/uno
* application/nano

## Configurer Firefox

![](https://raw.githubusercontent.com/Qliic/avrdude_py/master/avrdude_py_firefox.png)

## Télécharger et compiler

Une fois effectuée l'installation locale de avrdude_py et la configuration de Firefox, utiliser les URL suivants pour télécharger le code binaire et l'uploader dans le contrôleur Arduino.

* http://vps62579.vps.ovh.ca:8080/uno
* http://vps62579.vps.ovh.ca:8080/nano 

## Confirmation

Lorsque le programme a été chargé dans le contrôleur, une fenêtre de dialogue apparaît.

![](https://raw.githubusercontent.com/Qliic/avrdude_py/master/avrdude_py_firefox_success.png)


## TO DO

* automatiser la configuration de Firefox
* développer une interface pour le programme Python
* automatiser la recherche du port USB associé au contrôleur
* paramétrer les scripts en fonction du répertoire d'installation

