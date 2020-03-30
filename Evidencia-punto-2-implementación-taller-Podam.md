![](https://raw.github.com/jssosa10/Taller-Generacion-Datos/master/common/images/logo-uniandes.png)

## _2) Hacer una lista con las diferentes funciones con las que cuenta la herramienta Podam con su principal característica:_

Para trabajar con PODAM (acronimo de **PO**jo **DA**ta **M**ocker) debemos considerar las diferentes características que nos otorga:

* Introspección automática de las clases POJO para asignar a todos los atributos con datos aleatorios (este comportamiento puede ser personalizado).
* Personalización de la estrategia del proveedor de datos, exclusión de atributos basado en nombres y anotaciones.
* Permite el uso de anotaciones personalizadas tanto para proveer datos como excluir atributos.
* Es posible seleccionar entre constructores ligeros o robustos.
* Soporta los tipos primitivos de JAVA, enumeraciones, vectores, colecciones así como genéricos
* Habilita la definición de propias factorías para los casos que la introspección no sea suficiente

Es posible personalizar la asignación de datos de distintas maneras:

<img src="https://github.com/mtedone/podam/blob/develop/src/site/resources/uml/Type%20Hierarchy.png?raw=true">

1. Definiendo una estrategia global
En esta caso a la instancia de nuestra clase POJO se le asignaran datos aleatorios basado en un proceso de introspección `DataProviderStrategy`

2. Definiendo una estrategia a nivel atributo
En este caso es posible definir estrategias personalizadas para elementos y claves en cloecciones , mapas y vectores
`@PodamStrategyValue`

3. Personalizar el valor numérico a través de anotaciones para primitivas y _wrapper_
`@PodamDoubleValue`

4. Personalizar los valores y longitudes de atributos tipo _String_ a través de anotaciones
`@PodamStringValue`

5. Hacer exclusión a determinados atributos a través de anotaciones o por nombre
`@PodamExclude`

6. Ejecutar métodos mientras se asignan datos a los POJO
`DefaultClassInfoStrategy.getInstance().addExtraMethod`

Factorias en PODAM:
<img src="https://github.com/mtedone/podam/blob/develop/src/site/resources/uml/podam-architecture.png?raw=true">
