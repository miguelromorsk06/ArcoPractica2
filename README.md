# A

0x00 addi x1,x0,10
0x04 addi x2,x0,10
0x08 addi x3,x0,20
0x0c sw x1,0(x3)
0x10 sw x2,0(x3)
0x14 addi x4,x0,20
0x18 lw x5,0(x4)
0x1c lw x6,0(x4)

## A1 En los ciclos 1 a 3: ¿cuántas instrucciones se buscan por ciclo?

### 3 instrucciones


## A1 En los ciclos 1 a 3: A qué registro físico se renombra el x1 de la primera addi

### tg0 

## A1 En los ciclos 1 a 3 :¿A qué dos estructuras pasan las instrucciones en el ciclo 3  cómo se llama ese paso?

### Reorder buffer  y alu issue window . el paso es dispatch

## A2. ¿En qué ciclo empieza a ejecutarse la primera addi y en qué ciclo sale del ROB?

### 5 ciclos  y 6 ciclos 

## A2 La addi que apunta PC0x14 no depende de ninguna y, sin embargo, sale del ROB varios ciclos después de terminar: ¿por qué?

### Porque se ha de respetar el orden de instrucciones


## A3 En el ciclo 4, el dato del sw de PC 0x0c vale tg0: ¿qué significa y en qué ciclo llega el valor?

### El valor en el ciclo 5, sw significa store word

## A4 Tamaño del ROB. Haced una copia de Educational con Re-order buffer size = 4   volved a cargar Basic load/store. En el ciclo 4, ¿qué instrucciones se quedan esperando en Decode y por qué? ¿En qué ciclo pasa a la ER el sw de 0x10 y qué ha ocurrido en ese ciclo para que pueda hacerlo? ¿Cuántos ciclos tarda ahora el programa?

### sw tg1,0(tg2) y addi tg3 x0,20, porque esta lleno
### En la 6 que se ha liberado un hueco en el dispatch 
### 15 ciclos 

## A5  Emisión múltiple. Medid los ciclos de A_independientes_k12.s en una copia de Educational con 4 instrucciones buscadas por ciclo. (Al añadir una nueva se parte de Educational) y en AC-4ALU.json (cuatro ALU) con 1, 2 y 4 instrucciones buscadas por ciclo. ¿Por qué, con una ALU, no mejora nada buscar 4 por ciclo?

### Porque en la alu hay un cuello de botella 

## A5 Emisión múltiple Medid ahora los ciclos de A_dependientes_k12.s en AC-4ALU con 4 instrucciones buscadas por ciclo ¿Por qué la versión dependiente no mejora con la anchura?

### aumentar el número de instrucciones buscadas por ciclo no consigue acelerar las dependientes de la misma manera.


# B
