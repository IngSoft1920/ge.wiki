PETICIONES DE DATOS A OTROS GRUPOS:<br></br>
-->DHO:<br></br>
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

//Lo usamos para mostar los servicios disponibles a reservar por el usuario<br></br>
@GetMapping(/serviciosDisponibles/{nombre_hotel})<br></br>
Enviamos el nombre del hotel.<br></br>
Recibimos:<br></br>
{
"servicios_disponibles": String[]
}<br></br>

//Lo usamos para saber que disponibilidad mostrar a la hora de seleccionar la hora en cada reserva de servicio<br></br>
@GetMapping(/serviciosHoras)<br></br>
Enviamos el servicio del que queremos saber su disponibilidad(horas):<br></br>
{
"servicio":String
}<br></br>
Recibimos:<br></br>
{
"horas_disponibles": String[]
}<br></br>

//Lo usamos para listar todos los servicios que tiene reservados un usuario<br></br>
@GetMapping(/serviciosReservados)<br></br>
Enviamos el id del usuario y el id de reserva:<br></br>
{
"id_usuario": String,
"id_reserva": String
}<br></br>
Recibimos:<br></br>
{
"servicios_reservados": String[]
}<br></br>


ENVIO DE DATOS A OTROS GRUPOS:
----
