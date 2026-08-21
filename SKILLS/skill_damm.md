Au niveau de **Single student Enrollment**

Nous allons utiliser le Damm algorithm pour génerer des IDS au niveau de **leaner internal ID**.

Utilise cette fonction: ( tu peut aussi l'améliorer pour que ça te convienne ):

```
const DAMM_TABLE = [
  [0, 3, 1, 7, 5, 9, 8, 6, 4, 2],
  [7, 0, 9, 2, 1, 5, 4, 8, 6, 3],
  [4, 2, 0, 6, 8, 7, 1, 3, 5, 9],
  [1, 7, 5, 0, 9, 8, 3, 4, 2, 6],
  [6, 1, 2, 3, 0, 4, 5, 9, 7, 8],
  [3, 6, 7, 4, 2, 0, 9, 5, 8, 1],
  [5, 8, 6, 9, 7, 2, 0, 1, 3, 4],
  [8, 9, 4, 5, 3, 6, 2, 0, 1, 7],
  [9, 4, 3, 8, 6, 1, 7, 2, 0, 5],
  [2, 5, 8, 1, 4, 3, 6, 7, 9, 0],
];

function dammChecksum(digits) {
  const clean = String(digits).replace(/\D/g, "");
  let interim = 0;
  for (const digit of clean) {
    interim = DAMM_TABLE[interim][Number(digit)];
  }
  return interim;
}

function generateDammNumber(N, year) {
  if (!Number.isInteger(N) || N < 4) {
    throw new Error("N doit être un entier supérieur ou égal à 4");
  }
  const academicYear = year ?? new Date().getFullYear();
  const yearDigits = String(academicYear % 100).padStart(2, "0");
  const randomDigits = Array.from(
    { length: N - 4 },
    () => Math.floor(Math.random() * 10)
  );
  const body = yearDigits + randomDigits.join("");
  return yearDigits + "-" + randomDigits.join("") + dammChecksum(body);
}

function validateDammNumber(value) {
  if (typeof value !== "string" || !/^\d{2}-\d+$/.test(value)) {
    return false;
  }
  return dammChecksum(value) === 0;
}

```

- Donc A chaque fois qu'on veut faire une nouvelle **Single student Enrollment** , tu va génerer l'ID avec cette fonction et l'utiliser au niveau de **Learner Internal ID**. 

- Tu va utiliser l'annee **year** choisie au niveau du champ **Academic** et pour le **N** , utilise **13**. 

- Donc a chaque fois qu'on change l'année , assure toi de re-generer pour que ça prenne en compte cette nouvelle valeur de **Academic** year. 

- Mais avant d'assigner ce id générer , tu fait une requete enrollment pour voir s'il y a un student utilisant ce **Learner Internal ID**.  Si c'est le cas , tu re-genere un nouveau. mais si c'est pas le cas tu peut l'assigner au champs et continuer les operations.



- L'id ne change pas sur l'interface dans le champs **Learner Internal ID**. pourquoi ? corrige ça
- ça ne marche toujours pas. il y a toujours l'ancien ID qui ce génere. 
- je voudrais que quand on clique en meme temp sur Enroll Student , que ça genere l'ID et fasse les vérifications avant d'assigner. force l'assignation pour qu'il puisse utiliser celui du damm algo

- corrige un problème. quand j'ai changer l'annee de le formulaire au niveau de **Academic** , ça n'a pas regénerer l'ID. donc corrige ça

### NB:
- Lit tout le code pour comprendre l'architecture , la facons dont c'est codé, etc...
- Tu doit coder en suivant la façons dont les choses sont coder.
- Ne modifie aucune fonction
- Créer des propres fonctions pour travailler. ou utiliser des fontions existantes
- Ne casse pas la logique
- Pose des questions si nécéssaire
- Toujours faire un résumer de ce que tu a implémenté
