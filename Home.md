- code : 1 or 2 (default 1)

- prefix:
  * `1`: 
    * `Mobile > Fidélisation avec abonnement` (ADV, MEV ou RCS)
    * Open composante mobile modification (ADV, MEV ou RCS)
    * Open Multiligne Modification (MEV uniquement)
  * `2`: 
    * `Mobile > Souscription avec abonnement` (acquisition postpaid)
    * `Mobile > Montée en gamme` (MEG)
    * `Open Multiligne`: acquisition et meg-acquisition
  * `3`:
    * `Mobile > Fidélisation sans abonnement`, aka mobicarte modification
  * `4`: 
    * `Internet > SOFT`
    * Open composante internet modification 
  * `5`: Assurance
  * `6`:
    * `Convergence > Open`: acquisition, modification / migration (ADV, MEV ou RCS) 
    * `Convergence > Déjà OPEN`
  * `7`:
    * `Mobile > Souscription sans abonnement` (acquisition mobicarte)
  * `Z`: visionneuse
  * `E`: Etalement
  * `P`: Prise de commande
  * `C`: Offre Mobile OBS - VPC
  * `S`: Offre pro home et orange pro - VSE

- unique key: (based on prefix)
  * `1`: Par ordre de priorité:
    1. `ADV-…`
    1. `MEV-…`
    1. `RCS-…`

  * `2`: Num SIM pour les acquisition, num tel pour les meg et autres modifications (par ordre de priorités: numéro portés si portage, sinon le nouveau numéro pour les acquisitions)

  * `3`: numaccord_pcm.

  * `4`: ID magasin + YYYYMMJJHHMM + dernier caractère du nom du poste

  * `5`: chiffre unique disponible sur la dernière page

  * `6`: mobile part unique key based on prefix (1 or 2)

  * `7`: msisdn ( num tel )


=> final PDF name: prefix + unique key + PDF number
