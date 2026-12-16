# Image de base : la même qu'au niveau 1
FROM wordpress:php8.3-apache

# Toutes les 30 s, Docker demande la page de connexion.
# Si elle échoue 3 fois de suite, le conteneur passe en "unhealthy".
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD curl -fsS http://localhost/wp-login.php > /dev/null || exit 1
