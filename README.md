# Proyecto final: Juego de la Vida en FPGA

**Integrantes:**

- Daniel Jiménez Ortega
- América Fernanda Suárez Vázquez
- Luis Fabian Hernández Herrera
- Edwin Alejandro González Venegas

**Tarjeta:** ALINX AX7Z020B (Zynq xc7z020clg400-2). **Herramienta:** Vivado 2026.1. **Proyecto base:** `game_of_life/` del repositorio SBYAP_Vivado (640x480 a 60 Hz por HDMI).

**Video (máx. 1 min):** PENDIENTE: pegar aquí el enlace.

> Nota sobre los reportes: la PC donde se hicieron los cambios no tenía instalado el soporte del chip Zynq-7000, así que los LUTs, registros y WNS del cambio 2 se obtuvieron sintetizando e implementando el mismo diseño para un Artix-7 equivalente (xc7a35tcpg236-2, mismo tejido lógico y grado de velocidad -2). Son valores aproximados a los del xc7z020. PENDIENTE: repetirlos con el chip real si se instala el soporte.

---

## Cambio 1: glider nuevo

**Qué se pidió.** Agregar otro glider al patrón inicial, junto al glider gun y el acorn.

**Dónde.** `life_core.vhd`: constante `GLIDER` y función `init_grid`.

**Antes y después.**

```vhdl
-- antes (init_grid)
g := place(g, GOSPER_GUN, 2, 2);
g := place(g, ACORN, COLS*2/3, ROWS*2/3);

-- después
constant GLIDER : points_t := (
    (1,0),(2,1),(0,2),(1,2),(2,2));
...
g := place(g, GOSPER_GUN, 2, 2);
g := place(g, ACORN, COLS*2/3, ROWS*2/3);
g := place(g, GLIDER, 10, 30);
```

**Por qué funciona.** `place` activa en el tablero cada celda (x, y) de la lista, desplazada a (x0, y0). Al terminar `init_grid`, el resultado se usa como `INIT_PATTERN`, que se carga al arrancar y al presionar KEY1. El glider tiene 5 celdas y se colocó en (10, 30), una zona libre: el glider gun ocupa aprox. x de 2 a 37 y y de 2 a 10, y el acorn está más a la derecha y abajo.

**Coordenadas y movimiento.** Celdas (1,0), (2,1), (0,2), (1,2), (2,2), con esquina en (10, 30). Avanza en diagonal hacia abajo y a la derecha. Al llegar a un borde reaparece por el lado opuesto, porque `place` usa `mod ROWS` y `mod COLS` y `next_row` conecta los bordes.

**Cómo se comprobó.** PENDIENTE: describir lo visto en el monitor al presionar KEY1 y el segundo del video.

---

## Cambio 2: tablero de 160x120

**Qué se pidió.** Duplicar el tablero en cada dirección (de 80x60 a 160x120 celdas), de modo que las celdas pasan de 8x8 a 4x4 píxeles.

**Dónde.** `game_of_life_top.vhd`: constantes `COLS` y `ROWS`, asignación de `rd_row`, selección de la celda en el proceso de color y condición de la rejilla.

**Antes y después.**

```vhdl
-- antes
constant COLS : positive := 80;
constant ROWS : positive := 60;
rd_row <= vcount / 8 when vcount < V_VISIBLE else 0;
if x1(2 downto 0) = "111" or y1(2 downto 0) = "111" then ...
elsif row_data(to_integer(x1(9 downto 3)) mod COLS) = '1' then

-- después
constant COLS : positive := 160;
constant ROWS : positive := 120;
rd_row <= vcount / 4 when vcount < V_VISIBLE else 0;
if x1(1 downto 0) = "11" or y1(1 downto 0) = "11" then ...
elsif row_data(to_integer(x1(9 downto 2)) mod COLS) = '1' then
```

**Por qué es necesario cada uno de los cinco cambios.**

1. `COLS` de 80 a 160: el tablero necesita 160 columnas, y de este valor dependen el ancho de cada fila y de `rd_row_data`.
2. `ROWS` de 60 a 120: el tablero necesita 120 filas, y de este valor dependen el tamaño del arreglo del tablero y el rango de `row` y `rd_row`.
3. `vcount / 8` a `vcount / 4`: con celdas de 4 píxeles de alto, la fila del tablero es la línea de video entre 4 (0 a 119 para las 480 líneas visibles).
4. `x1(9 downto 3)` a `x1(9 downto 2)`: dividir x entre 4, en lugar de entre 8, descarta solo 2 bits y da la columna 0 a 159.
5. Rejilla con `"111"` a `"11"`: la línea de rejilla es el último píxel de cada celda, que con celdas de 4 píxeles se detecta con los 2 bits bajos en `"11"` (con 8 píxeles eran 3 bits).

**Ciclos por generación.** En el estado `STEP` el núcleo calcula una fila por ciclo del reloj de píxel (25 MHz), así que una generación tarda `ROWS` = 120 ciclos, más 1 ciclo para pasar de `IDLE` a `STEP` (121 en total; en el tablero base eran 61). El llenado aleatorio (`RAND`) escribe una fila cada `COLS` ciclos, es decir 160 x 120 = 19,200 ciclos (en el base, 80 x 60 = 4,800).

**¿Caben en el blanking vertical?** Sí. El blanking vertical dura 45 líneas x 800 ciclos = 36,000 ciclos. La generación (121 ciclos) usa menos del 1 % y el llenado aleatorio (19,200 ciclos) cerca del 53 %.

**Utilización y temporización** (reportes de Vivado, implementación completa, reloj de píxel de 25 MHz; valores para Artix-7 xc7a35tcpg236-2, ver la nota al inicio):

| Versión | LUTs | Registros | WNS (ns) |
| --- | --- | --- | --- |
| 80x60 (base) | 4,878 | 5,374 | +8.976 |
| 160x120 | 16,897 | 20,067 | +18.706 |

Los registros crecen porque el tablero se guarda en flip-flops, uno por celda: pasa de 80 x 60 = 4,800 a 160 x 120 = 19,200 (cuatro veces más), y eso explica casi todo el aumento de 5,374 a 20,067. El resto son los registros de fila (`prev_row`, `first_row`, `rand_row` y la salida de lectura), que ahora son del doble de ancho. Los LUTs crecen unas 3.5 veces por los multiplexores que seleccionan y escriben la fila del tablero y por la lógica de vecinas de `next_row` en filas más anchas. En un xc7z020 (53,200 LUTs y 106,400 registros) el diseño base usa cerca de 9 % de los LUTs y 5 % de los registros, y el de 160x120 cerca de 32 % y 19 %. El WNS es positivo en ambas versiones, es decir, se cumple la temporización a 25 MHz. No sabemos explicar por qué el WNS es mayor en la versión grande; depende de la colocación y del camino más largo de cada corrida, y no indica un empeoramiento. La versión base de esta comparación ya incluye el glider del cambio 1.

**Cómo se comprobó.** PENDIENTE: describir lo visto en el monitor (celdas de 4x4, cuatro veces más) y el segundo del video.

---

## Cambio 3: colores

**Qué se pidió.** Elegir una paleta propia para las celdas vivas, las muertas y la rejilla.

**Dónde.** `game_of_life_top.vhd`: constantes `COLOR_ALIVE`, `COLOR_DEAD` y `COLOR_GRID`.

**Antes y después.**

```vhdl
-- antes
constant COLOR_ALIVE : std_logic_vector(23 downto 0) := x"30E060";
constant COLOR_DEAD  : std_logic_vector(23 downto 0) := x"101418";
constant COLOR_GRID  : std_logic_vector(23 downto 0) := x"000000";

-- después
constant COLOR_ALIVE : std_logic_vector(23 downto 0) := x"816EFF";
constant COLOR_DEAD  : std_logic_vector(23 downto 0) := x"241652";
constant COLOR_GRID  : std_logic_vector(23 downto 0) := x"6B6B8F";
```

| Constante | Hexadecimal | Descripción |
| --- | --- | --- |
| `COLOR_ALIVE` | `816EFF` | violeta brillante (celda viva) |
| `COLOR_DEAD` | `241652` | morado muy oscuro (celda muerta) |
| `COLOR_GRID` | `6B6B8F` | gris azulado (rejilla) |

**Por qué funciona.** El proceso de color elige entre estas tres constantes según la posición del píxel y el estado de la celda, y el valor de 24 bits se envía a los codificadores TMDS. La rejilla es más clara que las celdas muertas para que se distinga con celdas de 4x4 píxeles.

**Canales TMDS.** Los 24 bits son `x"RRGGBB"`: los bits 23 a 16 (rojo) van al codificador `enc_r`, los bits 15 a 8 (verde) a `enc_g` y los bits 7 a 0 (azul) a `enc_b`. Por ejemplo, en `816EFF`: rojo 81, verde 6E y azul FF.

**Cómo se comprobó.** PENDIENTE: describir lo visto en el monitor y el segundo del video.

---

## Cambio 4: regla HighLife

**Qué se pidió.** Cambiar la regla de Conway (B3/S23) a HighLife (B36/S23): una celda muerta también nace con 6 vecinas.

**Dónde.** `life_core.vhd`, función `next_row`.

**Antes y después.**

```vhdl
-- antes (Conway)
if n = 3 or (n = 2 and cur(c) = '1') then

-- después (HighLife)
if n = 3 or (n = 6 and cur(c) = '0') or (n = 2 and cur(c) = '1') then
```

**Por qué funciona.** `n` es el número de vecinas vivas y `cur(c)` el estado actual de la celda. B36/S23 significa que una celda nace (Born) con 3 o 6 vecinas y sobrevive (Survive) con 2 o 3. La condición nueva agrega el nacimiento con 6 vecinas solo para celdas muertas (`cur(c) = '0'`). Con `n = 3` la celda queda viva siempre, ya sea que nazca o sobreviva. En hardware es una comparación más con un OR, y cada fila se calcula con la misma lógica.

**Cómo quedó la condición.** `n = 3 or (n = 6 and cur(c) = '0') or (n = 2 and cur(c) = '1')`.

**Diferencia con Conway al usar el llenado aleatorio (KEY2).** PENDIENTE: describir lo observado en el monitor (con HighLife se espera una evolución distinta a la de Conway) y el segundo del video.

---

## Cierre

El problema más difícil fue que la PC de trabajo tenía Vivado sin soporte para el chip Zynq-7000 de la tarjeta, así que no se podía abrir el proyecto ni generar el bitstream ahí. Se resolvió haciendo los cambios directamente en los archivos VHDL, comprobando que sintetizan e implementan para un Artix-7 equivalente y obteniendo los reportes con ese chip. PENDIENTE: indicar en qué equipo se generó `game_of_life_top.bit`.

## Cómo reproducirlo

1. Clonar el repositorio y abrir `game_of_life/game_of_life.xpr` en Vivado.
2. Ejecutar Generate Bitstream.
3. En Hardware Manager, conectar la tarjeta por JTAG (selector de arranque en modo JTAG) y programar el `.bit`.
4. Conectar un monitor por HDMI. Controles: KEY1 recarga el patrón inicial, KEY2 llena al azar, KEY3 pausa y KEY4 cambia la velocidad.

## Historial de commits

1. Proyecto base sin cambios
2. Cambio 1: agregar glider nuevo (constante GLIDER en init_grid)
3. Cambio 2: tablero 160x120 (COLS, ROWS, vcount/4, x1(9 downto 2), rejilla 4x4)
4. Cambio 3: paleta propia (viva 816EFF, muerta 241652, rejilla 6B6B8F)
5. Cambio 4: regla HighLife B36/S23 (nace con 6 vecinas)
