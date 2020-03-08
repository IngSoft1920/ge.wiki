PETICIONES DE DATOS A OTROS GRUPOS:
-->DHO:
//Lo usamos para listar las reservas de un usuario<br></br>
@GetMapping(/reservas/{id_usuario})<br></br>
Enviamos el id del usuario.<br></br>
Recibimos:<br></br>
{
"id_reserva": String,
"num_hab": Integer,
"fecha": String,
"nombre_hotel":String 
}

//Lo usamos para mostar los servicios disponibles a reservar por el usuario
@GetMapping(/serviciosDisponibles/{nombre_hotel})
Enviamos el nombre del hotel.
Recibimos:
{
"servicios_disponibles": String[]
}

//Lo usamos para saber que disponibilidad mostrar a la hora de seleccionar la hora en cada reserva de servicio
@GetMapping(/serviciosHoras)
Enviamos el servicio del que queremos saber su disponibilidad(horas):
{
"servicio":String
}
Recibimos:
{
"horas_disponibles": String[]
}

//Lo usamos para listar todos los servicios que tiene reservados un usuario
@GetMapping(/serviciosReservados)
Enviamos el id del usuario y el id de reserva:
{
"id_usuario": String,
"id_reserva": String
}
Recibimos:
{
"servicios_reservados": String[]
}


ENVIO DE DATOS A OTROS GRUPOS:
----
