# Rapport d'audit de sécurité - Application Android

## Informations générales
- **Application** : VulnerableApp
- **Package** : com.example.vulnerableapp
- **Version** : 1.0
- **Date d'audit** : 2026-05-26
- **Auditeur** : AIT OURAJLI MOHAMED

## Résumé exécutif
L'audit défensif de VulnerableApp a révélé une surface d'attaque très étendue due à une mauvaise gestion des composants exportés (Activités, Fournisseurs de contenu, Services). L'impact principal est la compromission des données utilisateur via le `UserDataProvider` et le contournement de l'authentification. Il est impératif de refermer l'accès à ces composants et d'appliquer le principe de moindre privilège.

## Méthodologie
- Analyse statique du manifeste Android
- Cartographie des composants exposés avec Drozer
- Vérification des protections en place
- Analyse des risques potentiels

## Découvertes principales
1. **Fuite de données utilisateur via le Content Provider** : `UserDataProvider` est exporté en lecture/écriture sans permissions restrictives.
2. **Contournement d'authentification** : L'accès à l'activité `LoginActivity` n'est pas restreint et l'activité `UserProfileActivity` possède un niveau de permission trop bas.
3. **Exécution de Service non autorisée** : `DataSyncService` peut être invoqué à tout moment pour lancer des synchronisations potentiellement abusives (DoS).
4. **Faux déclenchements via Broadcast** : `BootReceiver` écoute sans validation, permettant le spoofing d'intent de démarrage.

## Recommandations prioritaires
1. **Fermeture des exports inutiles** : Passer l'attribut `android:exported="false"` pour l'ensemble des activités internes et des services (ex: `UserProfileActivity`, `DataSyncService`).
2. **Protection des données** : Pour le `UserDataProvider`, appliquer une permission de niveau "signature" afin que seule une application autorisée puisse y accéder.
3. **Validation des Intents** : S'assurer que le `BootReceiver` valide l'origine de l'intent système pour éviter les usurpations.

## Annexes
- Annexe A : Tableau de triage complet (triage.csv)
- Annexe B : Dossier des preuves (preuves/)
- Annexe C : Mapping OWASP MASVS (détails dans le rapport et le tableau)
