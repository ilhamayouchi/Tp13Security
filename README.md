# TP 13 — Intégration OAuth2 (Google)

Java 17 ou 21, Maven, Spring Boot.
1. Créer un projet dans Google Cloud Console.
2. Configurer l'écran de consentement OAuth et créer un client OAuth 2.0 de type Application Web.
3. Ajouter l'URI de redirection autorisée : http://localhost:8080/login/oauth2/code/google
4. Copier le véritable Client ID et Client Secret (ne pas les publier). Si l'application est en mode test, ajouter le compte Google aux utilisateurs de test.
5. Définir les variables d'environnement puis lancer Spring Boot.

PowerShell (Windows) :
```powershell
$env:GOOGLE_CLIENT_ID="votre_client_id"
$env:GOOGLE_CLIENT_SECRET="votre_client_secret"
mvn spring-boot:run
```

Bash (Linux) :
```bash
export GOOGLE_CLIENT_ID="votre_client_id"
export GOOGLE_CLIENT_SECRET="votre_client_secret"
mvn spring-boot:run
```

Accéder à http://localhost:8080/profile, se connecter via Google, vérifier le nom, l'email et la photo, puis se déconnecter.
Le TP utilise la variante Google uniquement, comme autorisé dans le sujet.
