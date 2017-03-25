Cette documentation est en cours de traitement.

## Factures et bulletins de versement (Suisse)

#### Question:
* Comment procéder avec les factures et les bulletins de versement?

#### Description:

OpenOlitor peut créer des données de facture (montant, données d'adresse, n° BVR, ligne de codage pour BVR, etc.). Ces données de facture peuvent être imprimés sous forme de facture et bulletin de versement. Si un bulletin de versement BVR est choisi, OpenOlitor peut importer des fichiers ESR fournis par la banque et procède au traitement sémi-automatique des paiements.

#### Evaluation:
* Envoyer des factures oui ou non?
* Si oui, envoyer les factures par courrier ou par courriel?
* Si par courriel: il n'est pas possible d'envoyer des bulletins de versement utilisable au guichet postal ou pour des ordres physiques de paiement.
* Si par courrier ou par courriel: bulletins de versement rouges (paiements en faveur de comptes postaux ou bancaires suisses) ou oranges (paiements en faveur de comptes postaux ou bancaires, à l'aide d'un numéro de référence, BVR)?
* Si bulletins de versement rouges: neutre ou pré-imprimé?
* Si bulletins de versement oranges: bulletin "réel" ou faksimile (si par courrier: faksimile permet de ne pas imprimer la ligne de codage, les membres ne peuvent pas utiliser le bulletin que dans e-banking et non pas comme bulletin de versement "réel".)

#### Exemples:

#### Bilan:

## Types d'abonnement, distributions et types de distribution

#### Question:
* Comment configurer les types d'abonnement et les distributions dans OpenOlitor?

| Types d'abonnement        | Jours de distribution et dates de distribution           | Lieux de distribution  | Types de distribution
| ------------- |:-------------:| -----:| -----:|
| Un type d'abonnement réunit les abonnements qui ont les paramètres suivants en commun: nom du type d'abonnement, cadence de livraison, durée de contrat, délai de résiliation, solde minimu requis, nombre d'absence requis, code couleur, prix cible, prix par panier, pourcentage d'administration des producteurs.  | - | - | - |
| Grand végi  | lundi | tous les deux semaines, semaines impaires | dépot 1, dépot 2, depot 4, livraison par poste |
| Grand végi  | lundi | tous les deux semaines, semaines paires | dépot 5 |
| Grand végi  | vendredi | chaque semaine | dépot 8 |
| Petit végi  | lundi | chaque semaine | dépot 1, dépot 2, depot 4, depot 11, depot 12 |