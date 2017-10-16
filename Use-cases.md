### Affiche informations (hover)

|                        ID: | 1                                                                                                |
|---------------------------:|--------------------------------------------------------------------------------------------------|
|                     Titre: | Affiche informations (hover)                                                                                      |
|               Description: | L'utilisateur affiche les informations de la ville correspondant à sa localisation en passant la souris sur l'icon. |
|          Acteur principal: | L’utilisateur                                                                                    |
|             Préconditions: | Aucune                                                                                           |
|             Postconditions | Une infobulle contenant les informations s'affiche                                                                    |
|          Scénario nominal: | 1. L’utilisateur passe la souris sur l'icon.                |
|                            | 2. Le système envoie une requête à l'API de météo et affiche les informations sous forme d'infobulle.                                                         |
| Scénario(s) alternatif(s): | Aucun.                        |
|                    Statut: | OK                                                                                      |
|                    Auteur: | Dany Oliveira da Costa                                                                           |
|               Date/Version | 25.09.2017                                                                                       |

### Clique sur le lien météo

|                        ID: | 2                                                                                                |
|---------------------------:|--------------------------------------------------------------------------------------------------|
|                     Titre: | Clique sur le lien météo                                                                                     |
|               Description: | L'utilisateur clique sur le lien météo. |
|          Acteur principal: | L’utilisateur                                                                                    |
|             Préconditions: | Aucune                                                                                           |
|             Postconditions | La page avec la google map centrée sur sa localisation ainsi que la tooltip contenant la météo s'affiche.                                                                    |
|          Scénario nominal: | 1. L’utilisateur clique sur le lien météo.                |
|                            | 2. La page avec la google map s'affiche centrée sur sa localisation.                                                         |
|          Scénario nominal: | 3. Le système envoie une requête à l'API de météo et affiche le résultat dans une tooltip.                |
| Scénario(s) alternatif(s): | Aucun.                        |
|                    Statut: | OK                                                                                      |
|                    Auteur: | Dany Oliveira da Costa                                                                           |
|               Date/Version | 25.09.2017                                                                                       |

### Affiche la météo du lieu sélectionné

|                        ID: | 3                                                                                                |
|---------------------------:|--------------------------------------------------------------------------------------------------|
|                     Titre: | Affiche la météo du lieu sélectionné                                                                                     |
|               Description: | L'utilisateur clique sur un lieu sur la google map, les informations sur ledit lieu s'affichent. |
|          Acteur principal: | L’utilisateur                                                                                    |
|             Préconditions: | La google map s'est correctement affichée                                                                                           |
|             Postconditions | Une tooltip contenant les informations du lieu sélectionné s'affiche                                                                   |
|          Scénario nominal: | 1. L'utilisateur clique sur un lieu sur la google map.                |
|                            | 2. Le système récupère les coordonnées du lieu.
|                            | 3. Le système envoie une requête à l'API de météo et affiche le résultat dans une tooltip.                |
| Scénario(s) alternatif(s): | 2.1 Pas d'informations sur le lieu cliqué.                        |
|                    Statut: | OK                                                                                      |
|                    Auteur: | Dany Oliveira da Costa                                                                           |
|               Date/Version | 25.09.2017                                                                                       |
