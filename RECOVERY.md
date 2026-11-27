# Recuperación de `GUI_BTNS.PAS`

`gui_btns.pas` se reconstruyó a partir de `gui_btns.tpu`, una unidad `TPUQ` de
Turbo Pascal 7.0 con símbolos, tipos, números de línea, código y relocaciones.

## Evidencias

- La tabla de fuentes identifica `GUI_BTNS.PAS`, fechado el 22-08-2000 a las
  16:30:18, con 124 líneas.
- La interfaz contiene las ocho constantes originales, `TAction`, `PButton`,
  `TButton`, sus cuatro métodos y `NoAction`.
- Los cinco bloques de código corresponden a `NoAction`, `TButton.Init`,
  `TButton.Done`, `TButton.Test` y `TButton.Draw`.
- Los offsets de código coinciden con las líneas reconstruidas, incluida la
  última, la 124.
- SHA-256 del `.pas` corrupto de `origin/master`:
  `fd6d0a49470a54f8b2759202cc02a46d1c07f24f0174fbc324be20293ba38e02`.
- SHA-256 del `.tpu` original:
  `36949be83b55159772044544597efba2f17a24275f1cb150b6a53e9bc17c9a10`.

La inspección usó [`INTRFC70`](https://github.com/DosWorld/intrfc), la
documentación de TPUQ y el desensamblado 8086. Free Pascal 3.2.2 validó la
sintaxis en modo Turbo Pascal (`-Mtp`).

## Verificación con Turbo Pascal 7.0

La unidad se recompiló con `TPC.EXE` 7.0, instrucciones 286 (`{$G+}`) y sin
comprobación de pila (`{$S-}`). El resultado reproduce:

- el checksum de interfaz `1439`;
- los cinco bloques de código máquina, byte por byte;
- la sección de constantes, byte por byte.

El `.TPU` completo difiere por los metadatos de navegación y referencias del
IDE, que no forman parte del código enlazado.

El proyecto compila: 2.492 líneas, 42.240 bytes de código y 3.674 bytes de
datos. El `JUGS.EXE` recompilado tiene SHA-256
`4b1fb877a8144a1947a6e92f545ce68786661823cbf3c9980126caa19d3c3289` y se
probó en DOSBox Staging 0.83.0: inicia el modo VGA 640×480 de 16 colores y
muestra la interfaz gráfica.

## Alcance de la validación

Free Pascal no enlaza unidades `.TPU` de Borland. La validación sintáctica usó
sustitutos para `Graph` y el ensamblador 8086.

Una migración a una plataforma moderna requeriría sustituir `Graph` y el
ensamblador 8086 de `GUI_Mous`. La versión DOS funciona en DOSBox sin esos
cambios.
