crear una clase de datos --------> Animal.Kt
crear campos de texto -----------> outlinedTextField
guardar lo que escribe el usuario ------> rememberSaveable y mutableStateOf
crear una lista dinámica ----------> mutableStateListOf
conservar la lista al girar ------> rememberSaveable y listSaver
validar campos ------------------> trim . toIntOrNull . when
añadir un registro --------------> Button y animales.add
mostrar registros ---------------> LazyColumn . ítems . Card
eliminar un registro ------------> removeAll
crear identificadores -----------> ultimoId
mostrar un contador -------------> animales.size
limitar el número de registros ---> enabled y una condición if

MainActivity: actividad principal.
setContent: punto de entrada de la interfaz Compose.
GranjaTheme: tema visual.
Scaffold: estructura básica de pantalla.
Greeting: componente de ejemplo que muestra «Hello Android».