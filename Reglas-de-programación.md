# Reglas de programacion implementadas en el proyecto:

## Modelos
1. Haga la importación del HasFactory si realmente lo va a usar, de lo contrario elimínelo de los modelos.
2. Los modelos deben de tener por lo menos un método de validación para de esta manera estar seguros que los datos que se mandan por el formulario son los correctos.
3. Se debe hacer al inicio de cada modelo una descripción de los atributos que este tenga.
4. Utilice una sintaxis Camel Case para nombrar los métodos get y set del modelo.
5. Cada atributo debe tener su método get y puede o no tener el método set dependiendo de los requerimientos que se tengan.
6. Recuerde que cada modelo debe tener su respectivo método get y set para los atributos de date.

## Controladores
1. Utilice los métodos get y set para las operaciones que haga en el controlador.
2. Utilice una sintaxis Camel Case para nombrar variables, métodos, entre otros.
3. Siempre haga la validación de un formulario entrante en el modelo.
4. No haga llamados entre métodos de su controlador.
5. Nunca haga un echo en un controlador.

## Rutas
1. Cada ruta debe estar en un renglón independiente.
2. Toda ruta debe estar asociada a un controlador.

## Vistas
1. Todas las vistas deben ser hechas con Blade. 
2. Nunca abra y cierre PHP dentro de las vistas.
3. Toda vista debe extender del layout app. 
4. Use el lang en todas las vistas.

