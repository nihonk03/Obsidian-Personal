
Mostrar numero de cuenta banco + nro cuenta + titular  + moenda / contacto / telefono / 
Cetnrod e costo unico no mostrar siepre almacen central
Fecha entrega esperada a Fecha de recepcion
flujo de procesos de OC 
Mostrar firmas al final de OC segun flujo de aproibacion
Analista + CDS  0 limite   , Aprobacion Gerencia 300 000
guardar oc a guardar borrador   
Aprobar de Analista a GENERAR OC 
ANULAR EN UGAR DE CANCELAR 
coluna de ultima compra y boontn de historial de compras 

NOmbre de estados: Borrador , Generado (aprobado analista) , aprobado cds aprobado gg , anulado , Finalizado 

RECEPCION CON CAMBIO 
FEHA DE VENCIMIENTO NI LOTE NI PESO 
APROBACION EN HISTORIAL 
ESTADO 




erp.batidospitaya.com/modulos/compras/orden_compra.php  
Vamos a hacer los cambios visuales de la orden de compra tanto creado como en creacion

1. Una caja de Proovedor (media pagina izquierda) donde pondremos losa tos del nombre de provvedor , Contacto, telefono, Tipo de pago ; unicamente el provvedor se elige y los demas datos se muestran de la siguiente manera segun la configuracion del proveedor , esta configuracion se hace en erp.batidospitaya.com/modulos/compras/proveedor_detalle.php?id=33 ; contacto es el dato de la pestana contactos quien tenga asignado como contacto principal , telefono es el numero de telefono de ese contacto , tipo de pago es el tip de pago asignado a ese proveedor en la pestana de datos basicos
2. Una caja de Cuenta Bancaria (media paagina derecha a la derecha de la caja de provvedor) donde pondremos lo datos de la cuienta del provvedor elegido, ahi tendremos los datos de Banco de cuenta, Moneda de cuenta, numero de cuenta y titular de cuenta, estos datos igual son del numero de cuenta pricnipal del provedor que se confirua en la pagina del provedor en la pestana cuentas bancarias donde pueden haber varias pero asignado uno como pricnipal 
   una caja a too lo ancho de datos generales donde ira la moneda de la OC , notas internas, notas al provvedor, fecha de emision y fecha planidficada de entrega (verifica si no queda ningun dato acyual en l aire)
3. Las demas cajas hacia abajo se mantienen
   Dentro de la caja de productos si no hay notas de un proeducto no se muestra esa linea par ano saturar mucho la altura 
4. Limitar la cantidad de decimales a 2 en todas las numeros
   
   