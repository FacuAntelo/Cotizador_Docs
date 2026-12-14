# Backlog

Lo que falta hacer en OEMIA, para ir trabajándolo de a uno. Cada pedido tiene un número fijo
para nombrarlo («hagamos el 3»): los nuevos toman el siguiente y no se renumera. Antes de
anotar uno se aclaran las dudas, y lo decidido queda escrito en el pedido. Cuando se termina,
se borra de acá: queda en el historial de git y en el documento del tema.

## Etapa 6: publicar en internet

### 5. Un comando para la revisión rápida

Que revise solo lo de «Revisión rápida» en [PRODUCCION.md](PRODUCCION.md), incluido lo de
Postgres y Windows.

## Después de la etapa 6

Se decidió dejarlos para después de publicar. Las decisiones están en
[USUARIOS_Y_PERMISOS.md](USUARIOS_Y_PERMISOS.md#decisiones-tomadas).

### 6. Aviso de privacidad a los empleados

Ley 25.326: qué datos se guardan (usuario, nombre, IP, dispositivo, ingresos, cotizaciones,
registro de seguridad), para qué, cuánto tiempo, quién es el responsable y cómo pedir acceso,
corrección o borrado. Espera a que se defina el responsable (decisión 22). Conviene que lo
revise un abogado.

### 7. Restablecer la contraseña por mail y alertas por mail

Decisión 23. Solo para quien tiene mail; a los demás se la restablece un Administrador
(decisión 29).

## Matcher

### 12. Que el cotizador aprenda y dependa menos de la IA

Hecho en la rama `costos` (noviembre de 2026): el resolvedor local, las píldoras, cotizar solo
lo nuevo, eliminar filas con reporte, autocompletado, recomendaciones, pre-cotización, alias
aprendidos, abreviaturas por usuario y el recorrido de los repuestos sin resultado en
Monitoreo. Cómo funciona y sus límites: [RESOLVEDOR.md](RESOLVEDOR.md). El catálogo
normalizado y lo que queda por revisar: [CATALOGO_NORMALIZACION.md](CATALOGO_NORMALIZACION.md).

Falta:

- **Probarlo con el EPC y la IA de verdad.** En desarrollo se probó con lo guardado del EPC y
  sin cuenta de EPC ni de SAP: no se vio un pedido mixto (parte reconocida, parte leída por la
  IA) ni un número de pieza escrito en el pedido contra el EPC.
- **Revisar con un repuestero** los alias iniciales y qué pedidos de todos los días no se
  reconocen todavía (Monitoreo → Sin resultado dice cuántos ítems leyó la IA).
- **Que la pre-cotización adelante también precio y stock**, no solo el EPC.
- **Recomendaciones con las ventas** del DMS, cuando estén, y con los presupuestos guardados.
- **Tolerancia a errores de tipeo** en el resolvedor y en las sugerencias.
- **Atributos por número de pieza** (óptica LED o halógena, temperatura del termostato) y una
  lista editable de palabras de posición y lado. La posición y el lado siguen en la descripción
  de la entrada.
- **El asesor**: reutilizar sus respuestas por pedido y modelo de vehículo. Medirlo con casos
  fijos es el 25.

### 24. Fichas de repuestos: ambigüedades y piezas que el EPC no trae

Propuesta inicial, sin decidir. Salió en diciembre de 2026, revisando los alias aprendidos y los
repuestos que a los repuesteros les costó cotizar. Va aparte del plan de observabilidad y del
asesor nuevo, que no la incluye.

**El problema.** Ni el EPC ni la lista de precios distinguen piezas de una misma familia, y las
descripciones del EPC suelen ser pobres o estar mal:

- **Soportes de paragolpes trasero del Versa N17:** lleva dos por lado, uno largo y otro corto.
  852209KE0A es el largo y 852209KE0B el corto (lo confirmó Facundo en el EPC). Los cuatro
  números de los dos lados dicen «BRKT ASSY-RR BMPR SI»: solo cambia el precio.
- **Faro trasero derecho de la X-Trail T33:** el exterior y el interior son de la familia 26550
  (265506RA0A y 265506RF1A) y en la lista de precios los dos dicen «LAMP COMB RR,RH». En el EPC
  se distinguen solo por el código de recambio: 26550 y 26550+A.

**Tipos de ambigüedad**, con los casos de los repuesteros:

| Tipo | Casos | Idea |
|---|---|---|
| Una familia, piezas distintas | Faro trasero interior y exterior; soportes largo y corto; llanta de posición o de auxilio; sondas lambda y sensores de fase y de rpm (varios por vehículo); bujes de barra delanteros y traseros | Ficha del número: cada uno con su descripción propia («largo», «interior», «auxilio») |
| El lado falta o se cruza | Bieletas y sensores ABS (a veces tienen lado, a veces no); manijas iguales de los dos lados; bisagras 80400 y 80401 (la izquierda de un lado es la derecha del otro) | Regla en el código: si el mismo número sale para los dos lados o en dos familias, se muestra una vez con la cantidad |
| Un conjunto que trae otras piezas | El compresor trae la polea, que también se vende aparte; parrillas con la moldura cromada incluida o por separado; el zócalo viene con el lateral de carrocería; el over fender puede venir en dos partes, con otra familia | Ficha de la entrada: «puede venir con» y «también se vende aparte». Ficha del número: si en ese vehículo la incluye |
| El equipamiento cambia | Un termostato, dos (con familias distintas) o ninguno (caja termostática) | Ficha de la entrada: familias alternativas, que se buscan si la primera no trae nada |
| Cómo le dicen | Hay quien le dice «alma trasera» al crash box, y la entrada 324 «ALMA TRASERA» es la viga | Alias, o una aclaración cuando el nombre sirve para las dos |
| Nombres que se pisan | Emblema trasero y leyendas: la 84890 está en dos entradas, LEYENDAS (69) y EMBLEMA BAUL PORTON TRASERO (399); insignias en general | Ficha del número, o separar las entradas |
| Lleva otra pieza | El airbag lleva también la computadora central (MODULO CENTRAL AIRBAG, entrada 132) | Ficha de la entrada: «lleva también», con un aviso en la fila y un botón para agregarla |

**Dos fichas:**

- **La de la entrada del catálogo.** La carga la plataforma y vale para todos los
  concesionarios: qué puede traer, qué se vende aparte, qué lleva también, familias
  alternativas, si el lado es opcional y si puede haber varias en el vehículo.
- **La del número de pieza.** Se aprende: una descripción propia, para qué lado sirve y si
  incluye otra pieza. La carga el repuestero desde la fila cuando una familia trae varios
  números. Queda a validar, como los alias aprendidos; cuando la plataforma la confirma, vale
  para todos los concesionarios, porque el número es el mismo. Si la búsqueda del EPC trae el
  código de recambio (26550+A), la aplicabilidad y las fechas, se guardan solos: hoy el
  cotizador guarda solo el número (hay que ver si la respuesta los trae).

**Cómo se usarían:**

- **En la fila:** cada número con su descripción propia, y se pueden agregar varios (los dos
  soportes de cada lado).
- **En el resolvedor:** «interior», «largo» o «auxilio» en el pedido eligen el número.
- **En el asesor:** recibe las notas de las entradas en juego, para aclarar lo que corresponde.

**Repuestos que el EPC no trae pero corresponden al modelo.** Por ejemplo, códigos
promocionales de escobillas y sensores especiales, como el regulador de presión de la D40 o el
sensor de agua del filtro de combustible de la D23. También repuestos del catálogo que el EPC
no trae para ese modelo. Idea: números cargados a mano por modelo, que el cotizador ofrece
junto con lo del EPC.

**Por definir:**

- Cómo carga el repuestero la ficha del número sin frenar la cotización.
- Si la ficha del número vale solo en su concesionario hasta que la plataforma la confirma.
- Dónde se cargan los números que el EPC no trae: por modelo, por versión o por chasis.
- Qué hace el cotizador cuando el pedido dice algo («interior») que ninguna ficha conoce.
- Relación con el punto «Atributos por número de pieza» del 12.

### 25. Medir el asesor con casos fijos (evals)

Pedido el 14/12/2026, al pasar el asesor a Sonnet 5.5 con búsqueda web (el plan de
observabilidad de cotizaciones, etapa 3). Quedó fuera de esa etapa. Hoy no hay forma de saber
si un cambio de modelo, de esfuerzo o del prompt lo mejora o lo empeora: se prueba a mano con
algún pedido.

- **Un juego de casos fijos** sacado de productivo: pedido, vehículo, lo que entendió el
  matcher y la respuesta correcta (lo que el repuestero validó, eligió o presupuestó; Monitoreo
  ya guarda la consulta completa y cómo terminó cada ítem). Con casos de pieza única, de
  opciones, de kits y de piezas que el vehículo no lleva.
- **Un script que los corra** contra el asesor y diga cuántos acierta, cuánto cuesta y cuánto
  tarda, para comparar modelos, esfuerzos, el resumen del razonamiento y la búsqueda web.
- **Empezar a usar evals**: la skill `claude-api` tiene `build-eval` para armarlo (de dónde
  salen los casos, cómo se califica y el costo de cada corrida) y `hillclimb` para mejorar el
  prompt contra él. Cada corrida gasta en la API: se acuerda el presupuesto antes.
