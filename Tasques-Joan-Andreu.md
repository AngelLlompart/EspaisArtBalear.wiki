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