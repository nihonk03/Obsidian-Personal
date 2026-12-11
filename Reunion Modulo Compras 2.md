
- [x] Mostrar numero de cuenta banco + nro cuenta + titular  + moenda / contacto / telefono / 
- [x] Cetnrod e costo unico no mostrar siepre almacen central
- [x] Fecha entrega esperada a Fecha de recepcion
flujo de procesos de OC 
Mostrar firmas al final de OC segun flujo de aproibacion
Analista + CDS  0 limite   , Aprobacion Gerencia 300 000
- [x] guardar oc a guardar borrador   
- [x] Aprobar de Analista a GENERAR OC 
- [x] ANULAR EN UGAR DE CANCELAR 
- [x] coluna de ultima compra y boontn de historial de compras 

NOmbre de estados: Borrador , Generado (aprobado analista) , aprobado cds aprobado gg , anulado , Finalizado 

RECEPCION CON CAMBIO 
FEHA DE VENCIMIENTO NI LOTE NI PESO 
APROBACION EN HISTORIAL 
ESTADO 


Cambviar el boton Solcitar Version a Recepcion con Cambio , elimina el texto del modal que se abre "Al solicitar una nueva versión, la OC pasará a estado **EN_MODIFICACIÓN** y la factura asociada quedará bloqueada hasta que se apruebe la corrección." y "Mínimo 10 caracteres. Máximo 500." y el boton de llamara ACEPTAR en lugar de solciitar sin ningun icono

Despues de accionarse este boton me denbe de abrir la nueva version automaticamente en la pagina de Resumen 

Vamos a crear un nuevo permiso llamado historial_versiones que me habilitara la lista desplegable de Versión:                 V2 — PENDIENTE                              V1 — APROBADA (Vigente)
Si no tiene ese permiso unicamente me saldra como texto informativo la version en curso que siempre debe de ser la ultima y como texto informatico Version: 2




   
   