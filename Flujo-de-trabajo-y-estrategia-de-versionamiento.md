## Flujo de trabajo y estrategia de versionamiento
Como estrategia se han determinado los siguientes lineamientos.

* Se establecerá una rama principal denominada `main` sobre la cual se encontrara el código de producción o release estable.
* A partir de la rama `main` se derivara la rama `develop`, esta será la rama de trabajo para el código en desarrollo, a ella solo se es integrado código que ha pasado las pruebas (manuales o automáticas) y siendo resultado de una acción de "pull request", los cuales deberán ser aprobados por los miembros del equipo.
* De igual manera de la rama `main` se derivará, si es necesario, una rama `hotfix` que servirá de area de trabajo para corrección directa de errores del código en producción, no requiere del paso por `develop` y su integración se validara por medio de la pruebas automatizadas.
* De las rama de `develop` se ramificaran las ramas de desarrollo de features que son descritas en detalle en las historias de usuario del proyecto, cada rama estará atada a una HU y de allí derivará su nombre, el cual se determinara con los siguientes parámetros.
  * su nombre iniciara con la palabra `feature`
  * seguido del caracter "/"
  * luego del cual se establecerá el nombre de la historia de usuario. eg. HUXX, donde XX representa el numero dado a esta HU en la plantación del sprint respectivo.
  * luego de adicionará el simbolo "-"
  * finalizando el nombre con el componente a loa cual pertenece, como por ejemplo, _movil_, _web-backend_ o _web-frontend_
  * un ejemplo de nombre de rama será: `feature/HU004_web-backend`

 


GITFLOW como flujo de trabajo (Releases, Develop y ramas para cada feature/HUXX), nadie escribirá en Releases o Develop, sino en las ramas de features. como flujo de trabajo (Master, Develop y ramas para cada feature/HUXX), nadie escribirá en Master o Develop, sino en las ramas de features. Estas últimas se deben integrar en la rama de Develop vía “pull requests” y estos “pull requests” deberán ser aprobados por miembros del equipo de desarrollo luego de revisión del código y ejecución de pruebas locales. El proceso de integración debe hacerse siguiendo la modalidad “squash and merge”.

![diagrama_ramas](https://user-images.githubusercontent.com/78182716/232360139-cd70bbfc-2ebf-45d9-b571-f748d0b03aba.png)

