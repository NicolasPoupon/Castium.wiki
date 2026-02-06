<html><body>
<!--StartFragment--><h1 data-start="492" data-end="534"> Choix technologiques et justification</h1>
<h2 data-start="536" data-end="562">Objectif de cette étude</h2>
<p data-start="563" data-end="718">L’objectif de cette réflexion est d’identifier les <strong data-start="614" data-end="698">meilleures options techniques pour le développement et le déploiement de Castium</strong>, en tenant compte :</p>
<ul data-start="720" data-end="892">
<li data-start="720" data-end="774">
<p data-start="722" data-end="774">des contraintes d’un projet étudiant (budget, temps)</p>
</li>
<li data-start="775" data-end="828">
<p data-start="777" data-end="828">de la nécessité d’un <strong data-start="798" data-end="828">MVP fonctionnel rapidement</strong></p>
</li>
<li data-start="829" data-end="859">
<p data-start="831" data-end="859">de la <strong data-start="837" data-end="859">scalabilité future</strong></p>
</li>
<li data-start="860" data-end="892">
<p data-start="862" data-end="892">de la maintenance à long terme</p>
</li>
</ul>
<p data-start="894" data-end="998">Cette analyse compare plusieurs approches d’hébergement et de stack afin de justifier les choix retenus.</p>
<hr data-start="1000" data-end="1003">
<h2 data-start="1005" data-end="1043">Vue d’ensemble des options étudiées</h2>
<p data-start="1045" data-end="1088">Nous avons étudié trois grandes approches :</p>
Comparaison des options d’hébergement (MVP Castium)
🟢 Option 1 — PaaS / Serverless (choix retenu)

Principe

Frontend hébergé sur une plateforme PaaS (Vercel / Netlify)

Backend séparé (Render / Railway)

Base de données managée (Supabase / Firebase)

Avantages

Mise en place très rapide

Déploiement automatique via Git (CI/CD intégré)

URL publique + HTTPS (SSL) fournis automatiquement

Très faible maintenance

Parfait pour un MVP et des itérations rapides

Inconvénients

Limites des offres gratuites (CPU, quotas, mise en veille)

Moins de contrôle bas niveau sur le serveur

Peu adapté au streaming vidéo lourd à grande échelle

Pourquoi ce choix

Castium est un projet orienté produit et itération rapide.
Le PaaS permet de se concentrer sur la valeur fonctionnelle, pas sur l’infrastructure.

🟡 Option 2 — VPS gratuit (Oracle Cloud, Always Free)

Principe

Un serveur Linux unique hébergeant frontend, backend et base de données

Gestion manuelle de l’infrastructure (Node, Nginx, SSL, firewall)

Avantages

Contrôle total du serveur

Architecture centralisée

Pas de contraintes “serverless”

Inconvénients

Mise en place longue et technique

Maintenance élevée

Sécurité à gérer soi-même

Ressources limitées malgré le “gratuit”

Pourquoi non retenu

Trop coûteux en temps pour un MVP, et détourne l’effort du développement produit.

🔵 Option 3 — Plateformes tout-en-un (Replit / Glitch)

Principe

Frontend et backend sur une même plateforme en ligne

Aucune configuration serveur

Avantages

Démarrage extrêmement rapide

Aucun setup technique

Idéal pour un prototype jetable

Inconvénients

Très fortes limites CPU / RAM

Peu scalable

Support Nuxt/SSR limité

Peu réaliste pour un projet long terme

Pourquoi non retenu

Adapté à des démonstrateurs, mais pas à un projet structuré comme Castium.

Architecture retenue pour Castium

Frontend en PaaS + Backend dédié

Frontend : Nuxt 3 déployé sur Vercel

Backend : API Node hébergée sur Render / Railway

Base de données : Supabase (PostgreSQL + Auth + Storage)

Bénéfices

Séparation claire des responsabilités

Scalabilité progressive

Migration future vers un VPS ou cloud complet possible
</div></div>
<h3 data-start="4711" data-end="4737">Justification du choix</h3>
<p data-start="4738" data-end="4753">Nuxt 3 permet :</p>
<ul data-start="4754" data-end="4914">
<li data-start="4754" data-end="4783">
<p data-start="4756" data-end="4783">une <strong data-start="4760" data-end="4783">architecture claire</strong></p>
</li>
<li data-start="4784" data-end="4828">
<p data-start="4786" data-end="4828">une <strong data-start="4790" data-end="4828">séparation logique via composables</strong></p>
</li>
<li data-start="4829" data-end="4862">
<p data-start="4831" data-end="4862">un <strong data-start="4834" data-end="4862">rendu hybride performant</strong></p>
</li>
<li data-start="4863" data-end="4914">
<p data-start="4865" data-end="4914">une intégration naturelle avec Supabase et Vercel</p>
</li>
</ul>
<p data-start="4916" data-end="5011">👉 Il offre le <strong data-start="4931" data-end="4997">meilleur compromis productivité / performance / maintenabilité</strong> pour Castium.</p>
<hr data-start="5013" data-end="5016">
<h2 data-start="5018" data-end="5040">Conclusion générale</h2>
<p data-start="5041" data-end="5092">Le choix <strong data-start="5050" data-end="5086">Nuxt 3 + PaaS + services managés</strong> est :</p>
<ul data-start="5094" data-end="5211">
<li data-start="5094" data-end="5118">
<p data-start="5096" data-end="5118">cohérent techniquement</p>
</li>
<li data-start="5119" data-end="5141">
<p data-start="5121" data-end="5141">réaliste pour un MVP</p>
</li>
<li data-start="5142" data-end="5165">
<p data-start="5144" data-end="5165">évolutif à long terme</p>
</li>
<li data-start="5166" data-end="5211">
<p data-start="5168" data-end="5211">aligné avec les contraintes d’un projet EIP</p>
</li>
</ul>
<p data-start="5213" data-end="5304">Ce choix permet de se concentrer sur <strong data-start="5250" data-end="5271">la valeur produit</strong> plutôt que sur l’infrastructure.</p><!--EndFragment-->
</body>
</html>