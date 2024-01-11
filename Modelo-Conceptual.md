**User**
- id: Integer
- username: String
- password: String
- firstName: String
- lastName: String
- email: String
- address: String
- phone: String
- dateOfBirth: LocalDate
- rol: Role
- llamada: Llamada
- smsList: List<SMS>
- usoDatos: UsoDatos
- complaints: List<Complaint>
- options: Options

**Employee**
- id: Integer
- username: String
- password: String
- rol: Role

**Complaint**
- idreclamacion: int
- user: User
- issue: String
- text: String
- open: boolean
- respuesta: String

**Invoice**
- id: Long
- user: User
- services: List<Servicee>
- costo: int
- mes: int
- anno: int

**Llamada**
- id: Integer
- user: User
- fechaHora: LocalDateTime
- numeros: List<String>

**Options**
- id: Integer
- megasDisponibles: int
- roaming: boolean
- bloquearNumeros905: boolean
- numerosBloqueados: List<String>
- user: User

**Servicee**
- serviceId: Long
- nombre: String
- precio: int
- descripcion: String

**SMS**
- id: Integer
- user: User
- contenidoSMS: String
- numeroDestinatario: String

**UsoDatos**
- id: Integer
- user: User
- datosDiarios: List<Integer>
