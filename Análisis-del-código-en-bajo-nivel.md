_(Mencionamos la posición donde la CPU interpreta que es la pantalla, guardo la posición en D y me dirijo a la posición 0. Se inicia contador)_
`    @16384 (Pantalla) `
    `D=A`
    `@0`
    `M=D`



_(Mencionamos la posición donde se almacena el teclado, y luego la posición donde se detecta la tecla F. Con esta información ya la CPU sabe donde se ubica la tecla F y si la presiono, el programa continuará ya que 0-0=0)_
    @24576 (Teclado)
    D=M
    @70 (Tecla F)
    D=A-D
    @18 (Función de llenar pantalla) 
    D;JEQ

_(Se menciona de nuevo el teclado y aparece la tecla C almacenada en la posición 67. La CPU ya sabe esta información y por lo tanto, si presiono la tecla C, D=67-67=0 por lo tanto, el programa continuará. )_
    @24576 (Teclado)
    D=M
    @67 (Tecla C) 
    D=A-D
    @22 (Función de limpiar pantalla) 
    D;JEQ

    @4 (Compruebo cual tecla es presionada)
    0;JMP

()
    @1
    M=-1 
    @26 (llenar pantalla) 
    0;JMP

()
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