HEX site (version securisee, fichier unique)
============================================
Deploiement : envoyez index.html + _headers (Cloudflare Pages / Netlify) OU index.html + .htaccess (Apache).
Nginx : ajoutez dans le bloc server les lignes "add_header ... always;" avec les memes valeurs que _headers.
HTTPS obligatoire (les en-tetes HSTS/CSP l'exigent). Ne modifiez pas le <script> ou le <style> d'index.html sans
recalculer les empreintes sha256 de la CSP (sinon le navigateur bloque la page).

CE QUI EST PROTEGE
- CSP stricte par empreintes : aucun script/style inline autre que les notres, aucune ressource externe, aucune requete reseau (connect-src 'none').
- Pas de dependance tierce, pas de cookie, pas de formulaire, pas de traceur. Referrer supprime. Anti-iframe (X-Frame-Options / frame-ancestors).
- Liens externes en rel="noopener noreferrer". Aucune donnee utilisateur n'est lue ni ecrite en HTML.

CE QUI N'EST PAS (ET NE PEUT PAS ETRE) PROTEGE COTE NAVIGATEUR
- Le verrou Discord n'est PAS verifie : il suffit de cliquer sur le lien. Un vrai controle exige un bot/OAuth Discord sur un serveur.
- L'essai de 2 jours est une protection legere : un utilisateur habile peut la contourner. Un vrai controle exige un serveur de licences.
- L'exe n'est pas signe : Windows SmartScreen avertira. Un certificat de signature de code supprime l'avertissement.
- Compteurs et avis partages : impossibles sans base de donnees hebergee (retires de cette version).
