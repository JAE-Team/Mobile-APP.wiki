La nostra aplicació consta d'una barra de navegació de la qual podem seleccionar 5 vistes de la interfície:

-**Vista d'inici:** Aquesta vista es la que ens apareix per defecte al obrir l'aplicació, on tenim el logotip de la nostra aplicació.

-**Vista de perfil:** Amb aquesta vista l'usuari es pot donar d'alta a l'aplicació, això li permetrà fer operacions de pagament i cobrament, així com consultar la informació del seu històric de moviments.

-**Vista d'escàner QR:** Aquesta vista ens permet que, quan desitgem fer un pagament, escanegem el codi QR que ens genera l'usuari a qui tenim intenció de pagar. D'aquesta forma, podem enllaçar la nostra conta amb la transacció que ha obert l'usuari a la base de dades, confirmar que tota la informació es correcta (Per exemple que l'usuari no hagi rebut ja el pagament, evitant una duplicitat de pagaments) i acceptar o rebutjar el pagament-

-**Vista de cobrament:** Aquesta vista es per quan desitgem rebre moneda d'un pagament. Escrivim la quantitat que desitgem rebre i polsem un boto de confirmació. Això inicia el procediment de fer un pagament, crearà a la base de dades del sistema una transferència que haurà de ser acceptada per l'usuari que te que pagar. Un cop creada aquesta transferència, el servidor generarà un token que farem servir per generar un codi QR que apareixerà a la nostra aplicació. D'aquesta manera l'usuari que desitja fer-nos el pagament podrà escanejar aquest QR i enllaçar el seu dispositiu amb la transferència que esta pendent de ser acceptada, comprovar que existeix i esta la informació correcta, i fer el pagament.

Glossari: https://github.com/JAE-Team/NodeJS-API/wiki/Glossari-IETI_Corn

-**Vista d'historial de transaccions:** En aquesta vista podrem veure totes les transaccions en les que hem participat.