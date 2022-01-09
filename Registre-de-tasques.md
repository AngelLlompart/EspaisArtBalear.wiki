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

## Àngel (19/12/2021, 22/12/2021) total: 3,5hores
He realitzar el panel de insert, pot insertar un nou espai i té control d'errors necessari. També he introduït al dataAccess la connexió per a insertar els espais (insertEspais). 

## Jaume (22/12/2021) total: 6 hores 
Finalitzada la funcionalitat register, crea un usuari nou i li envia un correu per canviar la contrasenya, per validar que ha estat ell que ho ha volgut canviar.
Creada una nova classe per poder accedir-hi desde dues funcionalitats, Register i ForgotPassword(DRY).

## Jaume (26/12/2021) total: 2 hores
Interficie estandaritzada, tots els dialogs secundaris tenen el mateix tamany i els elements estan situats dins el mateix a la mateixa distància.
Tots els dialogs situats al centre de la pantalla.

## Àngel (22/12/2021, 26/12/2021, 29/12/2021) total 8 hores
Controlar errors en insert, implementades imatges, realitzada vinculació amb azure. Creat un ImageHelper per a no repetir-se amb les funcions necessaries per les iamtges. Creat un insert d'imatges i un visualitzar on de moment només es poden veure les imatges d'un espai.

## Àngel (02/01/2022) 3 hores
Afegir per escriure i llegir comentaris, afegit una previsualització de l'espai en el read panel i un botó clear en el insert. Millorat el dry, he pasat el downloadImage tant del MainForm com del Visualitzar al ImageHelper.

## Àngel (04/01/2022) 3 hores
Acabat el dialog visualitzar, no està ben fet visualment encara, arreglat problemes amb el HashMap de les descripcions. Afegit border als labels de les imatges i centrat si son imatges en vertical.

## Àngel (05/01/2022, 06/01/2022) total 6 hores:
Realitzat el panel modify, creant les queries per a modificar un espai i eliminar imatges. També implementant el visible, fent que el read només mostri els espais visibles. L'admin té un botó per veure els que no son visibles també. Creat un botó modify al read (només visible també per als admins) per a fer focus al panel modify amb el registre de l'espai seleccionat.

## Àngel (07/01/2022) total 2 hores:
Realitzar la cerca segons el registre o segons municipi.

## Àngel (09/01/2022) 4.5 hores:
Creat el dialog per a veure les dades d'usuari, he hagut de canviar dades de base de dades i del visualitzar ja que teniem el username com a pk. He posat el email com a pk ara. Creat 3 dialogs més, un per a modificar la contrasenya, un altra per a modificar el username i l'altra per confirmar el borrar el usuari.

## Joan Andreu (02/12/2021) 3 hores:
Tots els comentaris estan basats en els commits que he anat fent.

Crear el Forgot Password i ferlo funcional perque envi el correu al destinatari. Vaig tenir problemes amb el Protocol, pero ho vaig solucionar afegint aquesta linea: System.setProperty("mail.smtp.ssl.protocols", "TLSv1.2"); //Solucionar el error de protocol "Canvia el protocol del meu sistema".

## Joan Andreu (07/12/2021) 1 hora:
Canviar un petit fallo al User. 

## Joan Andreu (16/12/2021) 2 Hores:
Arreglar errors i fer funcional i practica la clase ForgotPassword, millora-lo esteticament. 

## Joan Andreu (22/12/2021) 3 Hores: 
Acabar de retocar el ForgotPassword i començar amb la nova clase ConfirmPassword per poder verificar el codi i la contrasenya, el codi si no es el enviat anteriorment sortira error i si les contrasenyes no cumpleixen els minim requisits soritra un missatge de advertencia.

## Joan Andreu (26/12/2021) 2 Hores: 
Acabar el confirmPassword i forgotPassword afegint control de errors i corregint petits fallos per fer-lo mes funcional. Començar a modificar-lo esteticament.

## Joan Andreu (09/01/2022) 6 Hores:
Acabar de fer els canvis a ForgotPassword i ConfirmPassword.
Modificar esteticament el ForgotPassword, ConfirmPassword, Register i Login. Basicament els transformava perque tots tenguessim mes o manco el mateix tipo de lletra i funcionalitats similars.
Control de errors que verifica si el correu es troba a la base de dades, control de errors per si el codi introduit i la contrasenya no cumpleix els requisits millorat. 
Creació de botons que quan passesis per damunt surtigues el simbol de Hand cursor i que canvies de color. Millora estetica als labels i textFields afegint la Font: Roboto. 