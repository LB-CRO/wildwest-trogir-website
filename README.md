# Wild West Trogir — Website (Deploy-Repository)

Fertig gebaute Website für www.wildwesttrogir.com, inklusive `.htaccess`
(https+www-Umleitung, Caching, Sicherheits-Header). Dieses Repository wird
von Hostinger (hPanel → Erweitert → GIT) direkt nach `public_html` deployt.

⚠️ Hier nicht von Hand editieren — die Quelle ist der Generator im Projekt
„web-Wild West Ciovo". Aktualisieren:

    python3 _build/build.py && python3 _build/hostinger.py
    rsync -a --delete --exclude .git WILDWEST-HOSTINGER-LIVE/ WILDWEST-GIT-DEPLOY/
    cd WILDWEST-GIT-DEPLOY && git add -A && git commit -m "Update" && git push

Danach in hPanel „Deploy" klicken (oder Webhook für Auto-Deploy einrichten).
