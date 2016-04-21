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
  * `1`: unique numbers given on last page. By order of priority:
    1. `adv-…`
    1. `mev-…`
    1. `rcs-…`

  * `2`: SIM number pour les acquisition, cell number pour les meg et autres modifications (par ordre de priorités: numéro portés si portage, sinon le nouveau numéro pour les acquisitions)

  * `3`: unique number (`pre-…`) if available on last page. Cell number otherwise.

  * `4`: store ID + YYYYMMJJHHMMSS

  * `5`: unique number available on last page

  * `6`: mobile part unique key based on prefix (1 or 2)

  * `7`: msisdn


=> final PDF name: prefix + unique key + PDF number
