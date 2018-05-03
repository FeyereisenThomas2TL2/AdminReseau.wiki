# Mission 2
## Difficultés rencontrées
 Nous avons eu quelques difficultés quant à la mise en place du DNS. En effet, notre fichier de zone a dû être modifiée à de multiples reprises, jusqu’à avoir un fichier de zone qui fonctionne. Nous accédons sans difficultés à nos pages web et les requêtes sur la base de données se font de manière fonctionnelle. A l’heure actuelle, notre container servant au DNS de nos sites web est parfaitement fonctionnel, la translation de nom de domaine se fait sans problèmes. Nous nous mettons donc rapidement à la partie mail du projet, étant donné que nous avons pris un peu de retard sur celui-ci, dû à ces problèmes de configuration du DNS.<br>
	Ensuite, au niveau du début de la partie mail du projet, nous avons eu un souci lors du lancement du container mail avec Postfix. En effet, nous avons un problème qui est toujours d’actualité avec Docker, certaines commandes que nous avions toujours utilisées jusqu’à présent ne fonctionnent plus dû certainement à la mise en place du container mail, qui a aussi provoqué un crash de tous les autres containers de manière inexpliquée. <br>
	Au niveau web nous avons améliorer notre infrastructure par la mise en place d’un seul container Apache au lieu de trois à la base. Nous avons implémenté le Virtual Hosting de nos sites web sur ce container afin de simplifier la réalisation du DNS. Nous avons donc trois sites web hébergé sur notre container Apache. Nous avons donc supprimé les anciens containers qu’on utilisait via le numéro de port.<br>

## Validation de la solution
## Mail
[Configuration Mail](https://github.com/FeyereisenThomas2TL2/AdminReseau/tree/master/MAIL)<br>
