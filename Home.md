- code : 1 or 2 (default 1)

- prefix:
  * `1`: 
    * `Mobile > Fidélisation avec abonnement` (adv, mev ou rcs)
    * Open composante mobile modification (adv, mev ou rcs)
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
    * `Convergence > Open`: acquisition, modification / migration (adv, mev, rcs) 
    * `Convergence > Déjà OPEN`
  * `7`:
    * `Mobile > Souscription sans abonnement` (acquisition mobicarte)
  * `z`: visionneuse

- unique key: (based on prefix)
  * `1`: Par ordre de priorité:
    1. `adv-…`
    1. `mev-…`
    1. `rcs-…`

  * `2`: Num SIM pour les acquisition, num tel pour les meg et autres modifications (par ordre de priorités: numéro portés si portage, sinon le nouveau numéro pour les acquisitions)

  * `3`: numaccord_pcm.

  * `4`: ID magasin + YYYYMMJJHHMM + dernier caractère du nom du poste

  * `5`: chiffre unique disponible sur la dernière page

  * `6`: mobile part unique key based on prefix (1 or 2)

  * `7`: msisdn ( num tel )


=> final PDF name: prefix + unique key + PDF number
