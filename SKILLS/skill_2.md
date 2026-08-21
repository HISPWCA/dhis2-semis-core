- Dans le fichier **ModalManager.tsx**, n'utilise pas d'expression régulier.tranforme le en du pure javascript
- au niveau **Bulk Enrollment** , lors de l'importation des données , applique aussi le checking du damm algorithm que tu a fait au niveau de **Search by Learner Internal ID**. Utilise le fichier excel **SEMIS_student_Enr.xlsx** pour voir un peut comment les choses sont présenter et quel champ corrspond a learn internal ID.

- Met à jour cette partie (**Enroll new Students**) pour qu'il puisse aussi faire la vérification en fesant un get pour voir s'il y a un student avec ce leaner internal ID , un peut comme la facons dont la vérfication est fait au niveau de nouvelle enrollement. Donc s'il y a , tu sort le méssage que ce learner id a été déjà utiliser. écris le text pour invalide learn et ce learner id a été déjà utiliser en rouge. reformule correctement ce learner id  est déjà utiliser.


- Au niveau de **Bulk enrollment** Lors de **Export Data Details** pour **Export Empty Template** au niveau de **Enrollments**, implement la génération du code damm  **Leaner Internal ID** aussi dans la column **Leaner Internal ID**. Tu peut lire la partie **Enroll student** pour comprendre comment générer et comment faire la vérification d'abors pour voir s'il y a pas encore un student avec cet ID.

- Au niveau de **Bulk enrollment** , assure toi qu'au niveau de **Enroll new Students** et **Update existing students** tu puisse appliquer la validation du code **Leaner Internal ID** avant de faire l'operation. Assure toi que la tache de la ligne 4 de ce fichier. est fait et correcte.

- Au niveau de **Bulk enrollment** ,Je rappel que lors de **Enroll new student** tu doit faire la vérification dans dhis2 pour voir s'il y a un student avec ce **Leaner Internal ID** générer par le damm algo. si c'est le cas tu doit regéner. Mais pour la partie **update existing students**, tu ne doit pas faire cette vérification parsque c'est la mise à jour.


- C'est parfait tout marche tres bien. maintenant avec d'écrir l'id dans le fichier excel , format l'affichage en ajouter des tirets

- c'est parfait. fait la meme pour l'**Export Existing students** ( le format de l'id Leaner Internal ID )

- Format le code  si  et seulement si le code est un code damm algo valide pour la partie  **Export Existing Students** lors du formattage dans le fichier excel
  

### NB:
- Lit tout le code pour comprendre l'architecture , la facons dont c'est codé, etc...
- Tu doit coder en suivant la façons dont les choses sont coder.
- Ne modifie aucune fonction
- Créer des propres fonctions pour travailler. ou utiliser des fontions existantes
- Ne casse pas la logique
- Pose des questions si nécéssaire
- Toujours faire un résumer de ce que tu a implémenté
