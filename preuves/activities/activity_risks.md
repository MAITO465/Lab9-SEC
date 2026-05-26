# Risques liés aux Activities

## 1. LoginActivity
- **Nom complet** : `com.example.vulnerableapp.LoginActivity`
- **Exporté** : Oui
- **Protections** : Aucune
- **Risques identifiés** : Contournement d'authentification ou accès direct à l'écran de connexion par des applications tierces.

## 2. UserProfileActivity
- **Nom complet** : `com.example.vulnerableapp.UserProfileActivity`
- **Exporté** : Oui
- **Protections** : Permission `com.example.vulnerableapp.permission.BASIC` (insuffisante)
- **Risques identifiés** : Accès non autorisé aux données du profil utilisateur si la permission requise est faible ("normal"). Un attaquant pourrait extraire des informations sensibles.
