## Requirements

Access to variables.json file 

## Modify the menu 

Menu can be modified and ordered as you want. 
You can add or remove element from the menu. 

You have 3 possibilities of menu entries : 

### Internal link 

`{
"type"			: "link",
"href"			: "pokemon",
"locale"		: "NAV_POKEDEX",
"icon"			: "fa-map-marker"
}`

* If you don't want to use a translated string you can replace "locale" by "text" 
* Icons are coming from [FontAwesome](http://fontawesome.io/icons/) 
* Friendly URLs must be called without the leading / ( see [How to create pages](https://github.com/brusselopole/Worldopole/wiki/Adding-page-to-your-project) ) 


### External link 

`{
"type"			: "link_external",
"href"			: "https://www.facebook.com/brusselopole/",
"text"			: "Facebook",
"icon"			: "fa-facebook-square"
}`

* External links must have the protocol specified ( http(s):// )  

### HTML content 

`{
"type"		: "html", 
"value"		: "<img src='https://assets.pokemon.com/assets/cms2-fr-fr/img/misc/gus/buttons/logo-pokemon-79x45.png' class='img-responsive'>"
}`

* **You must use simple quote ( ' ) in HTML no double quote ( " )**
 