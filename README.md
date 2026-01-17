BEM consiste en un metodo de organización orientado a grandes proyecctos donde se separan las partes de una página o proyecto en

-Bloques
-elementos
-atributos

Bloques: son aquellos contenedores que contienen solo la estructura del contenedor, como el padding, margin o el layout, por ejemplo una etiqueta main, header, footer
normalmente señalados con el nombre de la clase .bloque por ejemplo

Elementos: son las cosas que están dentro de los bloques y tienen tambien la configuración estructural del elemento, por ejemplo una tarjeta o un formulario o un botón
señalados con el nombre de clase del bloque padre seguido del elemento por ejemplo 
.Bloque__elemento

Atributos: son los modificadores de estilo de un elemento o bloque, aquí yace el diseño de las distintas cosas que están en la página
señalados con la clase del bloque o elemento que se quiere modificiar segido del nombre del atributo .bloque__elemento--atributo



por otro lado OOCSS (Oject Oriented CSS) toma tanto los bloques, elementos y los atributos y los categoriza como objetos, estos objetos son modulares y altamente reutilizables aunque en proyectos grandes la cantidad de objetos puede pasar a ser una cantidad demasiado grande para poder organizar adecuadamente.

SMACSS se centra en la organización en carpetas de los archivos de css permitiendo una estructura mucho más ordenada y permite trabajar con cantidades enormes de archivos diferentes sin perder demasiado el orden