# Ejecutar las pruebas

Para ejecutar las pruebas, ejecuta este comando desde el directorio del ejercicio:

```bash
$ julia runtests.jl
```

Para ejecutar con varios hilos (necesario para Frecuencia de letras en paralelo, opcional para otros ejercicios), ejecuta:

```bash
julia -t auto runtests.jl
```

La forma `auto` utilizará todos los núcleos de tu ordenador.
