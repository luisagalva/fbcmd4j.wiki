# Diagrama de flujo
![](https://dl.dropboxusercontent.com/s/1wvmdbnkfnzl0op/flujo.png?dl=0)

***

# Clases

## fbcmd4j.Main

Clase principal. Contiene el método:

** main(String[] args) **
Método que se encarga de interactuar con el usuario muestra en pantalla cuatro opciones para que el usuario pueda 
* Obtener Wall
* Obtener NewsFeed
* Publicar un link
`facebook.postLink(new URL("http://facebook4j.org"));`
* Publicar un estado
`facebook.postStatusMessage("Hello World from Facebook4J.");`

## fbcmd4j.Utils
Clase de apoyo con componentes de backend.

** generate: **
Genera la instancia del objeto facebook y es el encargado de acceder a los permisos por el usuario mediante un método POST de HTTP

** postFeed **
Dicho método se encarga de obetener los posts tanto del wall del usuario como el newsfeed, luego los parsea para ser mostrados en consola y da a elegir al usuario a guardar los resultados en un archivo .txt