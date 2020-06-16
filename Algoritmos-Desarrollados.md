## Garbage Collector
La clase Garbage Collector es una clase Singleton que se ejecuta en un lapso de cada 10 segundos utilizando un Thread para asi validar cuales instancias de los datos guardados por VSPointers, donde se encuentra con un 0 en su contador de referencias para proceder a eliminarlos. Una vez se encuentra que se realiza este proceso, entonces genera un archivo tipo JSON con las instancias que quedaron con su respectiva información: contador de referencias, dirección de memoria, valor del dato y tipo de dato para mostrarlo en el heap visualizer. Además también cuenta con métodos para aumentar o disminuir el contador de referencia de la instancia cuando sea necesario utilizando el id como diferenciador

## Funcionalidad del Remote Memory

Para diferenciar si un VSPointer es remoto o no, se utiliza un flag. De esta manera, en caso de ser local, se utiliza el garbage collector que se encuentra en la biblioteca dinámica. Por otra parte, si es remoto, procede a enviar la información necesaria para realizar la acción que se necesita. Esta información es enviada en formato json con la siguiente distribución: COMMAND, define la acción a realizar ya sea agregar una instancia, incrementar o decrementar el contador de refencias y obtener o establecer los valores de los datos que almacena los VSPointer; ID, especifica el id para conocer a cual VSPOinter se le debe de aplicar la acción.

La clase Remote Memory es la encargada de realizar la comunicación entre el VSPointer y el socket cliente.

Ahora bien, el server recibe está información, la parsea y realiza la acción especificada utilizando su propio garbage collector.