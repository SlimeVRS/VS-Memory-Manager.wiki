## Descripción del Problema

Para facilitar el uso de manejo de memoria de los programadores en C++ se propone crear una extensión para el IDE Visual Studio Code, esta va a servir como una herramienta para facilitar el manejo de memoria con funcionalidades como Heap Visualizer, Garbage Collector y Remote Memory.

## Arquitectura de la aplicación:

La aplicación debe funcionar por medio de una extensión de Visual Studio Code cuyo rol es ilustrar de una manera cómoda al usuario todas las posibilidades de la aplicación, para aplicar sus funcionalidades debe de llamar a una biblioteca dinámica de C++, donde va a manejar la memoria y aplicar los algoritmos que la aplicación tiene que hacer, es decir, la extensión solo servirá de interfaz.