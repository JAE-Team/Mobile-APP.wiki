Aquest procediment es fonamenta en un codi QR associat al token de pagament d’una transacció. El pagament amb QR s’inicia amb la persona que vol rebre aquest pagament, l’usuari beneficiari. Aquest accedeix a l’aplicació i crea una nova transacció especificant una quantitat, aquesta transacció estarà pendent de confirmar-se i finalitzar-se. Aquesta transacció no finalitzarà fins a ser acceptada o rebutjada per l’usuari que ha de pagar, l’usuari pagador. 

Aquesta nova transacció que esta pendent de confirmar-se es crea a la base de dades amb un token únic associat, generat aleatòriament. A partir d’aquest token, es crea un codi QR generat automàticament. Aquest codi QR es visualitzarà a l’aplicació del dispositiu mòbil de l’usuari beneficiari. L’Usuari pagador, escanejarà el codi i la seva aplicació comprovarà que el QR, del qual es llegeix un token, estigui associat a una transacció que existeixi dins l’aplicatiu i que no s’hagi tancant ni rebutjat, es a dir sigui una transacció que esta a l’espera de completar-se.

Un cop hagi comprovat que tot es correcte, podrà acceptar o rebutjar fer aquest pagament. El codi QR a l’aplicació actua com un nexe d’unió entre dos dispositius amb l’aplicació de moneda social per poder fer pagaments i alhora que quedin enregistrats a la base de dades.

Glossari: https://github.com/JAE-Team/NodeJS-API/wiki/Glossari-IETI_Corn

