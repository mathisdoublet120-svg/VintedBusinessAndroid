VINTED BUSINESS ASSISTANT — VERSION 5.0

INSTALLER POUR NE PLUS OUVRIR FIREFOX (ANDROID / SAMSUNG)

IMPORTANT : une page web ouverte dans Firefox restera dans Firefox. Une PWA ne peut pas forcer Android à changer de navigateur. Pour obtenir une vraie fenêtre d’application sans barre Firefox, il faut créer l’installation depuis Google Chrome.

1. Publie le contenu de ce dossier sur ton hébergement HTTPS (Netlify par exemple). Conserve index.html, manifest.webmanifest, sw.js et le dossier icons à la racine du site.
2. Sur ton Samsung, ouvre Google Chrome.
3. Dans Chrome, saisis l’adresse HTTPS de ton application. Ne passe pas par Firefox ni par un lien ouvert dans Firefox.
4. Dans Chrome, touche le menu ⋮ puis « Installer l’application ». Si ce choix n’apparaît pas, utilise « Ajouter à l’écran d’accueil ».
5. Confirme. Ferme l’onglet Chrome, puis lance la nouvelle icône Vinted Business depuis l’écran d’accueil ou le tiroir d’applications.
6. Supprime l’ancien raccourci qui ouvrait Firefox : appui long sur l’ancienne icône > Supprimer. Attention à ne pas désinstaller les données de l'application si tu souhaites les conserver.

OPTIONNEL — METTRE CHROME PAR DÉFAUT
Paramètres Samsung > Applications > Applications par défaut > Application de navigateur > Chrome. Cela évite que les liens ordinaires s'ouvrent dans Firefox, mais ne remplace pas l'installation PWA décrite ci-dessus.

MISE À JOUR
Remplace les fichiers du site hébergé par le contenu de cette version. Le cache passe en V5.0 et sera renouvelé lors de la prochaine ouverture en ligne. Ensuite, ouvre l'adresse dans Chrome et réinstalle la PWA si l'ancienne icône provenait de Firefox.

AFFICHAGE
Le manifeste utilise display=standalone et display_override=standalone/minimal-ui. Cela demande au navigateur compatible d'ouvrir l'application dans une fenêtre autonome. Le navigateur qui installe la PWA reste celui qui la lance : Firefox ne peut pas être transformé en Chrome depuis le code du site.

DONNÉES
Le stock est enregistré dans le stockage local du navigateur. Les données Firefox et Chrome sont séparées. Avant de changer de navigateur, ouvre l'ancienne application dans Firefox et exporte une sauvegarde JSON (onglet Stock), puis ouvre la nouvelle application dans Chrome et restaure le JSON.

FONCTIONS MÉTIER
- Gestion du stock, recherche, filtres et tri.
- Suivi des ventes et calculs de marge.
- Création d'annonces et génération de hashtags.
- Bot local guidé, import ponctuel des données Vinted.
- Calcul du prix d'achat maximum et budget d'achat.

LIMITES
Application indépendante, non affiliée à Vinted. Pas de connexion directe à un compte Vinted particulier, pas de publication automatique et pas de synchronisation entre navigateurs/appareils. Le bot actuel n'est pas une IA connectée.
