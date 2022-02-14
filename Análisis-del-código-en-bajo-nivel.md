_(Mencionamos la posición donde la CPU interpreta que es la pantalla, guardo la posición en D y me dirijo a la posición 0. Se inicia contador.  Ya que la pantalla está compuesta de 256x512 y en total, son 131072 bits, un pixel por lo tanto, será información de 16bits, que, si lo dividimos 13107/16=8192pixeles que compondrán la pantalla)_

     @16384 (Pantalla)
     D=A
     @0
     M=D



_(Mencionamos la posición donde se almacena el teclado, y luego la posición donde se detecta la tecla F. Con esta información, la CPU detectará si se presiona la tecla F y en caso tal, el programa continuará ya que D=70-70, lo que permitirá que el salto se de. En la posición 18, se almacenará la información para llenar la pantalla.)_

    @24576 (Teclado)
    D=M
    @70 (Tecla F)
    D=A-D
    @18 (Función de llenar pantalla) 
    D;JEQ

_(Se menciona de nuevo el teclado y aparece la tecla C almacenada en la posición 67. La CPU ya sabe esta información y por lo tanto, si presiono la tecla C, D=67-67=0 por lo tanto, el programa continuará. Además, en la posición 04 se guarda la información sobre que tecla es presionada )_

    @24576 (Teclado)
    D=M
    @67 (Tecla C) 
    D=A-D
    @22 (Función de limpiar pantalla) 
    D;JEQ

    @4 (Compruebo cual tecla es presionada)
    0;JMP

_(Si la tecla presionada es C, lo que deseo es que la pantalla se llene de pixeles negros. Esto lo hago con M=-1 ya que representará 16bits de negro en la pantalla y el ciclo terminará cuando el contador llegue a 0)_

    @1
    M=-1 
    @26 (llenar pantalla) 
    0;JMP

_(Si la tecla presionada es F, lo que deseo es que la pantalla se llene de pixeles blanco o borre la información. Esto lo hago con M=0ya que representará 16bits de negro en la pantalla y el ciclo terminará cuando el contador llegue a 0)_

    @1
    M=0 
    @26 (Llenar pantalla) 
    0;JMP

()
    @1
    D=M
    @0
    A=M
    M=D
    @0
    D=M+1
    @24576
    D=A-D
    @0
    M=M+1
    A=M
    @26 (llenar pantalla) 
    D;JGT

()
    @0 (Resetear el ciclo) 
    0;JMP