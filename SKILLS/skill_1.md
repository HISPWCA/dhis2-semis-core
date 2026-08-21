Au niveau de **Single student Enrollment**

1. tu va metre à jour la fonction du damm algorithme de géneration du ID.
2. je voudrais que la fonction genere l'id avec par defaut 10 caractere sans les tires **( - )**
3. Mais a l'affichage de cet id dans le champs de  **leaner internal ID**. tu format l'affichage pour qu'on est les 2 premiere caractère ( 2 derniere chiffre de l'année) et a la fin un autre tire avec ( dam check digit :):
    Exemple : **26-0483921-4** ( year of issuance ) - ( sequence within that year ) -  ( Damm check digit )
    Donc ce format serai juste afficher à l'affichage pour une lecture simple . mais la vrai valeur serai sans les tirects comme: ( 2604839214  (10 characters, no separators — this is what is stored and transmitted)
 )
4. Ajoute un console.log dans la fonction pour afficher la valeur formatter et la valeur réel.
5. Maintenant au niveau de la recherche, **Fill in at least 1 attribute to search.** / **Search by Learner Internal ID** au niveau **Learner Internal ID** , Au moment ou l'utilisateur saisie le code Learner Internal ID , tu vérifie automatiquement le code damm avec la fonction de véfication. si c'est incorrect , automatiquement tu déclanche l'erreur du champ et affiche le méssage : **Invalid Leaner internal id !**. assure toi qu'il commence a saisir le text avant de déclancher l'erreur.s'il saisie le numéro avec les tires tires , tu le reformate pour faire correctement la vérification puisque le vrai code na pas des tirès et vice verça.

6. Formate l'affichage aussi du numéro **Leaner Internal ID** dans l'affichage de la liste des students dans le tableau. mais vérifie bien d'abors si c'est un damm digit . si c'est le cas , tu peut formatter sinon tu laisse comxa.

7. Quand on ouvre un student en moment édit , le formatter de 'ID  ne marche pas. donc corrige ça. 
8. la vérification au niveau de **Search by Learner Internal ID* ne marche pas bien pour l'ID. quand je tape le bon ID , l'erreur pas.mais quand j'ajoute de mauvaise valeur , l'erreur ne sort plus. assure que tu fait correctement la vérification. Je voudrais aussi que le text soit bien écrit en rouge.

9. C'est tres bien . Maintenant met à jour toujours cette partie pour que quand on clique sur le boutton **Search student** au niveau de **Learner Internal ID** , que ça vérifie d'abors que c'est un dam digit. si c'est le cas , qu'il reformate sans les tires la valeur saisie dans le champs avant de faire la requetes qui est sous ce boutton. Mais si c'est pas un damm digit , alors tu ne fait rien sur la valeur saisie dans le champs

### NB:
- Lit tout le code pour comprendre l'architecture , la facons dont c'est codé, etc...
- Tu doit coder en suivant la façons dont les choses sont coder.
- Ne modifie aucune fonction
- Créer des propres fonctions pour travailler. ou utiliser des fontions existantes
- Ne casse pas la logique
- Pose des questions si nécéssaire
- Toujours faire un résumer de ce que tu a implémenté
