# Integra 1.2

[**Abrir Integra en el navegador**](https://josemiguellezana.github.io/Integra-web/) · [Historial de versiones](CHANGELOG.md)

Integra aproxima integrales definidas mediante la **regla de Simpson 1/3 compuesta**. Muestra qué aporta cada recinto y permite explorar cómo cambia la integral al mover el extremo superior.

## Prueba la diferencia entre área e integral

1. Escribe `x` en **Función f(x)**, elige los límites `-1` y `1` y deja las unidades vacías.
2. Introduce `4` subintervalos por recinto y pulsa **Calcular área**.
3. Observa los dos recintos. El rojo, bajo el eje, tiene área 0,5. El azul, sobre el eje, también tiene área 0,5. El **área total es 1** y la **integral con signo es 0**.
4. Escribe `0` en el campo de la abscisa bajo la gráfica y pulsa Intro. Desde −1 hasta 0, el área parcial vale **0,5** y la integral acumulada vale **−0,5**. Al mover el punto hasta 1, el área parcial aumenta a **1** y la integral vuelve a **0**.

También puedes pulsar directamente en la gráfica, arrastrar el punto o usar el deslizador.

## Funciones y unidades

- Introduce una función continua y límites en orden creciente. Se admiten expresiones como `2 + sen(x)`, `x^2` o `exp(-x^2)`. Los ángulos se expresan en radianes. El selector de ejemplos y la guía de uso están en la aplicación.
- Las unidades de ambos ejes son opcionales. Puedes introducir símbolos o nombres. Integra reconoce productos de unidades y convierte las escalas compatibles. Si no reconoce la combinación, muestra el producto de las unidades indicadas.
- Para un ejemplo de trabajo mecánico, introduce `x^2` entre 0 y 3 con 6 subintervalos, metros en la abscisa y newtons en la ordenada. El resultado es **9 J**.

## Cálculo paso a paso

Selecciona un recinto para consultar su ancho de paso, la tabla paginada de puntos y los coeficientes de Simpson. Los pesos siguen la secuencia 1, 4, 2, 4, …, 1. La aplicación multiplica la suma ponderada por un tercio del ancho de paso.

Elige un número par entre 2 y 100 000 **por recinto**. Para comprobar la estabilidad, duplica ese número y compara los resultados. La detección numérica de cambios de signo puede omitir cruces muy próximos. Evita intervalos con discontinuidades o polos.

## Uso local y publicación

Descarga el proyecto, descomprime el archivo y abre `index.html` en un navegador moderno. El HTML contiene los estilos y el código JavaScript. Funciona sin conexión, MAMP, PHP ni bases de datos.

GitHub Pages sirve la raíz de la rama `main` de [Integra-web](https://github.com/josemiguellezana/Integra-web). Para publicar una actualización, cambia el número visible de versión, revisa los ejemplos, actualiza este documento y añade una entrada al principio de [CHANGELOG.md](CHANGELOG.md). Sube los archivos revisados a `main`, etiqueta esa revisión y comprueba la página publicada.
