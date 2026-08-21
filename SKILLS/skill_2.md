- Dans le fichier **ModalManager.tsx**, n'utilise pas d'expression régulier.tranforme le en du pure javascript
- au niveau **Bulk Enrollment** , lors de l'importation des données , applique aussi le checking du damm algorithm que tu a fait au niveau de **Search by Learner Internal ID**. Utilise le fichier excel **SEMIS_student_Enr.xlsx** pour voir un peut comment les choses sont présenter et quel champ corrspond a learn internal ID.

- Met à jour cette partie pour qu'il puisse aussi faire la vérification en fesant un get pour voir s'il y a un student avec ce leaner internal ID , un peut comme la facons dont la vérfication est fait au niveau de nouvelle enrollement. Donc s'il y a , tu sort le méssage que ce learner id a été déjà utiliser. écris le text pour invalide learn et ce learner id a été déjà utiliser en rouge. reformule correctement ce learner id  est déjà utiliser.

### NB:
- Lit tout le code pour comprendre l'architecture , la facons dont c'est codé, etc...
- Tu doit coder en suivant la façons dont les choses sont coder.
- Ne modifie aucune fonction
- Créer des propres fonctions pour travailler. ou utiliser des fontions existantes
- Ne casse pas la logique
- Pose des questions si nécéssaire
- Toujours faire un résumer de ce que tu a implémenté
