KIRIKOU TOP UP — fichiers du site

Fichiers :
- index.html : structure de la page
- style.css : design responsive
- script.js : choix du jeu, catalogue, sélection des packs et commande WhatsApp

IMPORTANT — avant la mise en production :
1. Le numéro WhatsApp est actuellement 0382833982 (à confirmer/remplacer dans script.js).
2. Le catalogue PUBG est vide : ajoutez les packs UC et leurs prix.
3. La recherche UID/IGN réelle nécessite l'API d'un fournisseur autorisé. Renseignez UID_LOOKUP_API et adaptez le format de réponse selon sa documentation. Sans API, le site indique clairement que la recherche n'est pas activée.
4. Le paiement automatique nécessite un contrat et des identifiants API auprès d'un prestataire de paiement (MVola, Orange Money ou Airtel Money selon leurs conditions), ainsi qu'un backend sécurisé. Ne placez jamais de clés secrètes dans script.js.
5. La livraison automatique des diamants/UC nécessite aussi un fournisseur officiel ou autorisé et son API. Le site actuel envoie la demande sur WhatsApp ; il ne débite pas et ne livre pas automatiquement.

Pour tester : ouvrez index.html dans un navigateur.
Pour publier : téléversez les trois fichiers sur votre hébergement ou GitHub Pages.
