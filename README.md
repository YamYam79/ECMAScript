# ECMAScript
// // 1- Définir le tableau des tâches 

const tasksOfTheDay = [
    { title1: 'Faire les courses', done: false },
    { title2: 'Nettoyer la maison', done: true },
    { title3: 'Planter le jardin', done: false }
];
// ENTRE CROCHETS : TABLEAU ET ENTRE ACCOLADES : C'est un objet

// parcourir (passer sur chaque case du tableau) tasOfTheDay pour afficher le titre de chaque tâche
// Afficher les objets du tableau

// tasksOfTheDay.title = console.log('Faire les courses', 'Nettoyer la maison', 'Planter le jardin');
// pour afficher plusieurs index à la suite
tasksOfTheDay.forEach((title) => console.log('Nettoyer la maison'));

for (const task of tasksOfTheDay) {
    console.log(task.title);
}

tasksOfTheDay.forEach((task) => {
    console.log(task.title);
})

// 2- Ajouter une tâche

const addTask = (taskList, newTask) => {

    const newTaskList = [...taskList, newTask];
    return newTaskList;
}
// Exercice avec Bastien :
// const listVide = [];
// const newTaskBread = {title: 'acheter du pain', done: true}
// const resolt = addTask(listVide, newTaskBread);
// const liste2 = [
//     {
//         title: 'Créer la liste',
//         done : true
//     }
// ]
// const task2 = {
//     title: "Ajouter la tâche",
//     done: false
// }
// const resolt2 = addTask(liste2, task2);
// console.log(resolt);
// console.log(resolt2);


// 3- Effacer une tâche par son titre :

function removeTask(tasklist, title) {
    const removeTaskList = [...taskList, Array.filter(tasksOfTheDay.title1)];
    return removeTaskList;
}

// 4-Basculer l'état d'une tâche
// Crée une fonction toggleTaskStatus(task), qui bascule l'état done d'une tâche.

// Tu dois modifier l'objet reçu en paramètre, utiliser un opérateur ternaire, et retourner la tâche modifiée.

function toggleTaskStatus(task){
    const firstTask = (task) ? "done" : "not done";
    return firstTask;
}

const taskDone1 = toggleTaskStatus(false);
const taskDone2 = toggleTaskStatus(true);

console.log(taskDone1);
console.log(taskDone2);



// 5. Afficher les listes de tâches
// Crée une fonction showTasks(taskList, status) qui parcourt la liste passée en paramètre et qui, en fonction d'un paramètre, affiche dans la console :

// soit uniquement les tâches complétées
// soit seulement celles qui sont incomplètes
// soit toutes les tâches


function showTasks(taskList, status) {

    for (const task of taskList) {
        if (task.done === true && status == "complétées") {
       console.log(task.title);
        }

     if (task.done === false && status == "en cours") {
        console.log(task.title);
         }
        
    if (status == "toutes") {
              console.log(task.title);
         }
     }
}
const tasksOfTheDay = [
    { title: 'Faire les courses', done: false },
    { title: 'Nettoyer la maison', done: true },
    { title: 'Planter le jardin', done: false }
];

showTasks(tasksOfTheDay, "complétées");
console.log("___");
showTasks(tasksOfTheDay, "en cours");
console.log("___");
showTasks(tasksOfTheDay, "toutes");
console.log("___");

