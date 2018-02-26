# avrdude_py
**avrdude_py** est petit projet permettant d'appeler, lors du téléchargement par Firefox d'un fichier HEX, l'utilitaire avrdude permettant de flasher un Arduino Uno ou un Arduino Nano. Le fichier binaire téléchargé en format HEX est le fichier uploader dans le contrôleur.

Pour que le chargement automatique fonctionne, il faut utiliser et configurer le fureteur Firefox qui permet de spécifier le programme à exécuter sur réception d'un fichier de type MIME particulier.  

## Type MIME

Les types MIME offerts sont : 
* application/uno
* application/nano

## TO DO

* automatiser la configuration de Firefox
* développer une interface pour le programme Python
* automatiser la recherche du port USB associé au contrôleur

## Configurer Firefox


![](https://raw.githubusercontent.com/Qliic/avrdude_py/master/avrdude_py_firefox.png)

