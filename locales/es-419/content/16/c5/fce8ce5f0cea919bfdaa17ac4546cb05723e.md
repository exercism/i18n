# Ejecutar las pruebas

Para ejecutar las pruebas, ejecuta este comando desde el directorio del ejercicio:

```bash
$ julia runtests.jl
```

Para ejecutar con varios hilos (necesario para Parallel Letter Frequency, opcional para los demás ejercicios), ejecuta:

```bash
julia -t auto runtests.jl
```

La forma `auto` usará todos los núcleos de tu computadora.
