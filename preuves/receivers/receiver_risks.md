# Risques liés aux Receivers

## 1. BootReceiver
- **Nom complet** : `com.example.vulnerableapp.BootReceiver`
- **Exporté** : Oui
- **Protections** : Aucune validation
- **Risques identifiés** : Un attaquant peut usurper l'intent de démarrage `BOOT_COMPLETED` sans privilège particulier, forçant l'application à déclencher ses processus internes à la demande.
