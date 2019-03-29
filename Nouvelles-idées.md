 - Identifier le stage Microsoft en fonction d'une VM
 - Utiliser les variables systèmes pour stocker des informations concernant le module
```[System.Environment]::SetEnvironmentVariable('`variable','valeur',[System.EnvironmentVariableTarget]::Machine)```
 - Repérer le boot sur VHD (pour les hostXXX)
 - Insérer des informations du stage dans un fichier sur le VHD
 - Remplacer la commande new-ib1Nat par une configuration du Nat du switch "Default"
