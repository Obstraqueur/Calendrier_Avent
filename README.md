# Calendrier de l'Avent

Une méditation par jour, du 30 novembre à Noël : https://obstraqueur.github.io/Calendrier_Avent/

Les vraies pages du livret, en français et en anglais (bouton FR / EN, ou `?lang=en`).

Page unique (`index.html`, sans dépendance). Les pages du livret sont publiées **chiffrées**
(`assets/avent/<année>/<langue>/<jour>-<n>.bin`, AES-GCM, une clé par jour). La clé d'un jour est donnée par
Supabase (fonction `advent_cards`, migration `Cadeaux_de_Noel/supabase/migrations/20261203120000_avent_cartes.sql`)
seulement à partir de ce jour-là, heure de Paris : impossible de lire en avance. Les couvertures (`c30.webp`,
`c01.webp`…) sont en clair.
