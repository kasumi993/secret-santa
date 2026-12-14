# Secret Santa du séminaire

Petite appli web pour le jeu du Secret Santa : chaque participant choisit son nom et la personne à qui il offre, puis reçoit au lancement une carte avec un mot en wolof ou en pulaar, un numéro et les indices à garder pour les autres.

- `index.html` : l'appli des participants (carte animée, recto et verso)
- `admin.html` : l'espace orga (`/admin`), protégé par mot de passe
- Les données sont dans Supabase ; personne, admin compris, ne voit qui offre à qui.

Site statique, aucun build : Vercel le sert tel quel.
