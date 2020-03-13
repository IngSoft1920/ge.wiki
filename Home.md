PETICIONES DE DATOS A OTROS GRUPOS:<br></br>
-->DHO:<br></br>
//Lo usamos para listar las reservas de un usuario<br></br>
@GetMapping(/reservas)<br></br>
Enviamos:<br></br>
{<br></br>
"id_usuario": Integer,<br></br>
}<br></br>
Recibimos:<br></br>
{<br></br>
"id_reserva": Integer,<br></br>
"num_hab": Integer,<br></br>
"fecha": String,<br></br>
"nombre_hotel":String <br></br>,
"is_check_in": Boolean<br></br>
}

//Lo usamos para mostar los servicios disponibles a reservar por el usuario<br></br>-------HECHO-------<br></br>
@GetMapping(/serviciosDisponibles)<br></br>
Enviamos:<br></br>
{<br></br>
"nombre_hotel": String<br></br>
}
Recibimos:<br></br>
{<br></br>
"servicios_disponibles": String[]<br></br>
}<br></br>

//Lo usamos para saber que disponibilidad mostrar a la hora de seleccionar la hora en cada reserva de servicio<br></br>
@GetMapping(/serviciosHoras)<br></br>
Enviamos el servicio del que queremos saber su disponibilidad(horas):<br></br>
{<br></br>
"servicio":String<br></br>
}<br></br>
Recibimos:<br></br>
{<br></br>
"horas_disponibles": String[]<br></br>
}<br></br>

//Lo usamos para listar todos los servicios que tiene reservados un usuario<br></br>
@GetMapping(/serviciosReservados)<br></br>
Enviamos el id del usuario y el id de reserva:<br></br>
{<br></br>
"id_usuario": Integer,<br></br>
"id_reserva": Integer<br></br>
}<br></br>
Recibimos:<br></br>
{<br></br>
"servicios_reservados": String[]<br></br>
}<br></br>

//Recibir asuntos disponibles para las incidencias<br></br>
@GetMapping(/incidencias)<br></br>
Enviamos:<br></br>
{}
<br></br>
Recibimos:<br></br>
{<br></br>
"asuntos": String[]<br></br>
}<br></br>

ENVIO DE DATOS A OTROS GRUPOS:<br></br>
-->DHO:<br></br>
//Mandamos el servicio que se quiere reservar
@PostMapping(/reservar_servicio)<br></br>
Enviamos:<br></br>
{<br></br>
"nombre_servicio":String,<br></br>
"hora_servicio": String,<br></br>
"num_personas": Integer,<br></br>
"id_usuario": Integer,<br></br>
"id_reserva": Integer<br></br>
}<br></br>
Recibimos:<br></br>
{}<br></br>

//Mandamos la incidencia de la que se quiere informar<br></br>
@PostMapping(/informarIncidencia)<br></br>
Enviamos:<br></br>
{<br></br>
"id_usuario": Integer,<br></br>
"id_reserva": Integer,<br></br>
"asunto": String,<br></br>
"mensaje": String<br></br>
}<br></br>

Recibimos:<br></br>
{}<br></br>

//Mandamos la reserva de una mesa<br></br>
@PostMapping(/reservarMesa)<br></br>
Enviamos:<br></br>
{<br></br>
"id_usuario": Integer,<br></br>
"id_reserva": Integer,<br></br>
"nombre_hotel": String,<br></br>
"nombre_restaurant": String,<br></br>
"hora": String,<br></br>
"num_personas": Integer<br></br>
}
Recibimos:<br></br>
{}<br></br>

//Enviamos el encargo de comida que se quiere hacer a una habitacion<br></br>
@PostMapping(/enviarEncargoComida)<br></br>
Enviamos:<br></br>
{<br></br>
"id_usuario": Integer,<br></br>
"id_reserva": Integer,<br></br>
---TODAVIA POR DEFINIR---
}

//Enviamos la hora a la que va a hacer check in el cliente<br></br>
@PostMapping(/envioCkeckIn)<br></br>
Enviamos:<br></br>
{<br></br>
"id_usuario": Integer,<br></br>
"id_reserva": Integer,<br></br>
"hora_llegada": String,<br></br>
"mensaje": String <br></br>
}<br></br>
Recibimos:<br></br>
{}

//La hora a la que va a hacer check out el cliente<br></br>
@PostMapping(/envioCkeckOut)<br></br>
Enviamos:<br></br>
{<br></br>
"id_usuario": Integer,<br></br>
"id_reserva": Integer,<br></br>
"hora_salida": String,<br></br>
}<br></br>
Recibimos:<br></br>
{}

//Pedimos la factura NO definitiva de una reserva de un cliente<br></br>
@PostMapping(/envioFactura)<br></br>
Enviamos:<br></br>
{<br></br>
"id_usuario": Integer,<br></br>
"id_reserva": Integer,<br></br>
}<br></br>
Recibimos:<br></br>
{<br></br>
"factura": PDF??<br></br>
}<br></br>





