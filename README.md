# enedis


Ajouter un système de score de déperdition. une note de 0 à 100 et on prends 3-8 critères lié à la déperdition (méthode 3CL-DPE 2021)

-> coefficient de déperditions globales de l'enveloppe GV (exprimé en W/K), parfois rapporté au volume ou à la surface habitable pour obtenir un ratio de comparaison

## Modèle médaillon en place :

workspace.dpe.silver_dpe_neuf       -> workspace.dpe.bronze_dpe_neuf  --> workspace.dpe.gold_dpe_reporting ---> workspace.dpe.dpe_reporting_pbi 
workspace.dpe.silver_dpe_existant   -> workspace.dpe.bronze_dpe_neuf

0 workspace.dpe.silver_dpe_neuf \
0 workspace.dpe.silver_dpe_existant \
1 workspace.dpe.bronze_dpe_neuf \
1 workspace.dpe.bronze_dpe_existant \
2 workspace.dpe.gold_dpe_reporting \
3 workspace.dpe.dpe_reporting_pbi \



champ : score_enveloppe 0-100 score dep en fonction de la surface habitable du logement ramené au mettre carré singulier pour analyser


#### Code couleur 

Bleu fonçé : #021B7D
Gris Clair : #F0F0F0
