# Instrucciones

Elena es la nueva responsable de calidad de una fábrica de periódicos.
Como acaba de llegar a la empresa, ha decidido revisar algunos de los procesos de la fábrica para ver qué se puede mejorar.
Ha descubierto que los técnicos hacen muchas comprobaciones de calidad a mano.
Ve una buena oportunidad para la automatización y te pide a ti, que eres desarrollador autónomo, que escribas software para monitorizar las máquinas.

## 1. Comprobar el nivel de humedad de la sala

Tu primera misión es monitorizar el nivel de humedad de la sala de producción.
Un sensor ya informa de la humedad de la sala como porcentaje.

Define el procedimiento `humidity-check`, que recibe el porcentaje de humedad.

- Si la humedad es mayor que 70, lanza un error con `error`.
  Su who debe ser `'humidity-check`, y la humedad debe ser su único irritante.
  El mensaje queda a tu criterio.
- En caso contrario, devuelve `#t`.

```scheme
(humidity-check 60)   ; => #t
(humidity-check 100)  ; raises an error, with the irritant 100
```

## 2. Comprobar si hay sobrecalentamiento

Elena está muy contenta con tu primera tarea y te pide que monitorices la temperatura de las máquinas.
Mientras charlas con un técnico, Greg, te enteras de que, si la temperatura de una máquina supera los 500 °C, los técnicos empiezan a preocuparse por el sobrecalentamiento.

Cada máquina tiene un sensor que mide su temperatura interna.
El sensor es muy sensible y a menudo se rompe, y entonces los técnicos tienen que cambiarlo.
Un sensor averiado informa de `#f` en lugar de una temperatura.

Más adelante tendrás que reaccionar de forma diferente a los dos problemas, así que deben lanzar tipos distintos de excepción.

Define el procedimiento `temperature-check`, que recibe la temperatura.

- Si el sensor está averiado, lanza una violación de aserción con `assertion-violation`, con `'temperature-check` como su who.
- Si la temperatura es mayor que 500, lanza un error con `error`.
  Su who debe ser `'temperature-check`, y la temperatura debe ser su único irritante.
- En caso contrario, devuelve `#t`.

```scheme
(temperature-check 500)  ; => #t
(temperature-check #f)   ; raises an assertion violation
(temperature-check 800)  ; raises an error, with the irritant 800
```

## 3. Define un error de máquina

Cuando una máquina tiene problemas, quieres una sola excepción que informe de todos ellos.

Define el tipo de registro `machine-error`, con dos campos:

- `humidity-problem`: un símbolo que nombra el problema de humedad, o `#f` si no hay ninguno;
- `temperature-problem`: un símbolo que nombra el problema de temperatura, o `#f` si no hay ninguno.

```scheme
(define problem (make-machine-error #f 'overheating))

(machine-error-humidity-problem problem)     ; => #f
(machine-error-temperature-problem problem)  ; => overheating
(machine-error? problem)                     ; => #t
```

## 4. Monitorizar la máquina

Ahora reúne las comprobaciones.
Define el procedimiento `machine-monitor`, que recibe la humedad y la temperatura, y ejecuta ambas comprobaciones.

- El problema de humedad es `'humidity-too-high` si `humidity-check` lanzó un error, y `#f` en caso contrario.
- El problema de temperatura es `'sensor-broken` si `temperature-check` lanzó una violación de aserción, `'overheating` si lanzó un error, y `#f` en caso contrario.
- Si hay algún problema, lanza un registro `machine-error` que contenga ambos.
- Si todo va bien, devuelve `#t`.

```scheme
(machine-monitor 42 450)  ; => #t
(machine-monitor 42 550)  ; raises a machine-error with the problems #f and overheating
(machine-monitor 82 #f)   ; raises a machine-error with the problems humidity-too-high and sensor-broken
```
