# Fer una classe user i una taula a la base de dades, fer un dialog per a fer un registre(contrasenya cifrada a la base de dades), un altre per login, en el login posar botons per a fer registre si no tens compte o per si t’has oblidat la contrasenya, enviar mail(cercar internet).
# Crear un boolean per a administrador/no-administrador. Per al no-admin bloquear o ocultar coses.
# Crear les taules de espais, comentaris i imatges en la base de dades amb les dades per defecte.
# No admins- poden consultar espais (fer un read) i fer comentaris (insert comentaris), per tant crear button per a agregar comentaris
# Admins poden insertar, modificar espais i ocultar-los o fer que es mostrin. Per a fer això darrer, afegir un nou atribut a la base de dades de tipus boolean anomenat Obert, i al READ fer un select where Obert = true;
# Els usuaris poden veure i canviar les seves dades (excepte el email), també poden eliminar el compte.
# S’ha de fer un search per als espais (empleant where a la query amb les dades emplenades)
# A l’hora de inicialitzar dades, canviar U

## Tots:
Hem creat un projecte amb maven, cadascú ha afegit les dependències i l’hem vinculat amb una base de dades. Hem creat per començar una llista de classes per a començar a treballar. Primer ens posam a treballar sobre el registre i login, creant una classe users i una taula a la base de dades

## Àngel:
En el login, he afegit un jtextField per al userName, i un jpasswordField per a la contrasenyam, a més d’un botó per a login i dos làbels que quan son clickades duen a les classes de ForgotPassword i Register, respectivament. Si es tanca la finestra de login manualment, s’atura el programa.

He afegit al mainForm que quan s’obri apareixi el login, després he creat la connexió (a la classe DataAccess) amb la base de dades d’usuari per a obtenir un arrayList de tots els usuaris. A la classe login, comprovar que el username i password introduïts coincideixen amb algun dels ja existents, si es el cas es crea un usuari loginUser, si no, surten finestres indicant l’error. Si l’usuari loginUser no es admin, s'oculta el CRUD.

## Tots:
Hem definit les classes d’espai, comentaris i imatges i, hem creat les taules a les bases de dades.

## Àngel:
He realitzat la connexió amb la taula d’Espais per a poder llegir les dades, i he afegit un read en el mainForm.

## Jaume:
Implementada funció de register, si l’usuari o el correu nou ja existeix, no deixa afegir el nou usuari, surt un Dialog amb el missatge d’error corresponent.

