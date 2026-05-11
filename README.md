# italiapaghe-visitatori.github.io

Organization page (root) per il subdomain `italiapaghe-visitatori.github.io`.
Unico contenuto: redirect a `/visitor-registration-system/admin/login.html`
preservando hash e query string. Serve per i magic-link di Supabase Auth
(invito + reset password) che atterrano sul root del subdomain a causa di
un comportamento di GoTrue che tronca il path del `site_url`.
