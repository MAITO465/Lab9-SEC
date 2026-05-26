# Risques liés aux Providers

## 1. UserDataProvider
- **Nom complet** : `com.example.vulnerableapp.UserDataProvider`
- **Exporté** : Oui
- **Protections** : Aucune vérification stricte sur lecture et écriture.
- **Risques identifiés** : Vulnérabilité majeure permettant l'extraction ou la modification de la base de données SQLite locale par une application tierce sans élévation de privilège (vol d'informations, injection SQL).
