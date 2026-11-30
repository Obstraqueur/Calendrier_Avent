# Calendrier de l'Avent

Une méditation par jour, du 30 novembre à Noël : https://obstraqueur.github.io/Calendrier_Avent/

Page unique (`index.html`, sans dépendance). Les textes viennent de la base Supabase du site
[Cadeaux de Noël](https://github.com/Obstraqueur/Cadeaux_de_Noel) via la fonction `advent_public` :
le serveur ne renvoie que les cases déjà ouvertes (heure de Paris), on ne peut donc pas lire en avance.
Les couvertures des cases sont dans `assets/avent/<année>/`. Pour changer le contenu, on modifie le
calendrier depuis le site Cadeaux de Noël (ou dans Supabase, table `advent_days`).
