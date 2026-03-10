## Ejercicio 2: Modelado en Clases y Mi primer Perro o Gato en OpenGL :)
Para la construcción de muchos de los puntos necesarios para dibujar mi imagen se empleó el software de geogebra para graficar puntos y construir triangulos para plasmarlos facilmente mediante código.

Se siguió la estructura sugerida, dando como resultado:
```
Graficacion-por-Computadoras-Practica2/
    ├── CMakeLists.txt             
    ├── shaders/                   
    │   ├── basic.vert
    │   └── basic.frag
    ├── include/                   
    │   └── shaders_utils.h
    └── src/                       
        ├── main.cpp
        └── shaders_utils.cpp
```

El .txt necesario para cmake fue actualizado para emplear las herramientas requeridas en la práctica, como glfw y glew, las cuáles ya tengo instaladas en el sistema, por lo que no fue necesario instalar en tiempo de compilación. En dado caso de que en prácticas futuras esto sea necesario, se harán los respectivos cambios. 

### Ejecución:
En el directorio raíz del proyecto
```
cmake -B build
cmake --build build
```
Para correr el programa:
```
./build/opengl_intro 
```
