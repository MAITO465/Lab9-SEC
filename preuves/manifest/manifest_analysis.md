# Analyse du Manifeste (AndroidManifest.xml)

Les commandes Drozer ont mis en évidence l'exposition injustifiée des composants suivants :
- Les balises `<activity>`, `<service>`, `<receiver>` et `<provider>` ont été marquées avec `android:exported="true"`.
- Aucun `<intent-filter>` n'est accompagné de restrictions de vérification de l'appelant.
- Manque de permissions spécifiques (`signature` protectionLevel) pour restreindre l'accès intra-entreprise aux données du `UserDataProvider`.
