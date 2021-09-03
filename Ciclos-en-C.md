Existen muchas situaciones en las que necesitamos repetir operaciones, como por ejemplo, para realizar una sumatoria, recorrer los elementos uno a uno de un arreglo o realizar una búsqueda por los datos de una lista. Existen dos alternativas, principalmente, que son la **recursión** (en donde buscamos un "punto de partida" y luego construimos una función en base a mecanismos que nos permitan llegar a dicho punto de partida [próximamente habrá un artículo sobre ello]) y las **iteraciones** o *loops*. En C, las iteraciones se realizan con tres instrucciones básicas: `for`, `while` y `do...while`.

# Ciclos `for`

El ciclo for es un *loop* de un tipo conocido como *top-driven*: primero evalúa, luego ejecuta, si la evaluación dice que se debe continuar. Su estructura incluye buena parte de la lógica de un *loop* en sí misma:

```C
for( [expresión 1]; [expresión 2]; [expresión 3])
    declaración
```

[Trabajo en progreso]