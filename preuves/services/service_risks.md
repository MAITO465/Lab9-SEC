# Risques liés aux Services

## 1. DataSyncService
- **Nom complet** : `com.example.vulnerableapp.DataSyncService`
- **Exporté** : Oui
- **Protections** : Aucune
- **Risques identifiés** : L'absence de validation de l'intent d'entrée permet à toute application d'initier la synchronisation de données à la demande. Ceci peut mener à des attaques de type DoS (surcharge batterie/réseau) ou manipulation malveillante des données cibles.
