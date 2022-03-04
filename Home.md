Diego García Rueda  A01735217

1.- Introducción:
En este reporte se muestra la actividad de movimiento de un objeto en Processing y las interacciones que tiene el entorno con el objeto, en esta situación se programaron las interacciones del objeto con el background modificando su color. 

2.- Código:
Para el desarrollo de esta actividad se realizo en un espacio de 680 x 680 pixeles. De la misma forma se declaro el objeto siendo de tipo _Kirby_. A partir de esto se declararon los atributos de esta clase junto a los constructores utilizados para cada uno de los atributos.

```c
class Kirby {
  color c;
  color c2;
  color BGc;
  float xpos;
  float ypos;
  float xspeed;

Kirby(color tempC, color tempc2, color tempc3, float t_xpos, float t_ypos,float t_xspeed){
    c = tempC;
    c2 = tempc2;
    BGc = tempc3;
    xpos = t_xpos;
    ypos = t_ypos;
    xspeed = t_xspeed;
}
```
Despues de establecer los atributo sde la clase _Kirby_ se determinan sus métodos._Display_ mostrará el dibujo del objeto

```c
    stroke(0);
    fill(c);
    // xpos = 55, ypos = 95
    ellipseMode (CENTER);
    ellipse (xpos+92, ypos+5 , 25 , 40);  //mano derecha
    fill(c2);
    ellipse (xpos+75, ypos+50, 45 , 25);  //pie derecho
    fill(c);
    ellipse (xpos+45, ypos+5 , 100, 95);  //cuerpo
    fill(c2);
    ellipse (xpos+55, ypos+19 , 12, 8);  //boca
    
    fill (0);
    ellipse (xpos+38, ypos-1   , 14 , 34);   //Ojo izquierdo
    fill (255);
    ellipse (xpos+38, ypos-8   , 9 , 12);   //Pupila izquierda
    fill (0);
    ellipse (xpos+70, ypos-1   , 14 , 34);  //Ojo derecho
    fill (255);
    ellipse (xpos+70, ypos-8   , 9 , 12);   //Pupila derecha
    fill(c);
    ellipse (xpos   , ypos+5 , 25 , 40);   //mano izquierda
    fill(c2);
    ellipse (xpos+25, ypos+50, 45 , 25);   //pie izquierdo
```
También se establecen los métodos de movimiento del objeto, siendo uno correspondiente a cada tecla, los métodos quedaron de la siguiente manera:
```c
  void moveW() {;
    if (ypos == 40) {
      BGc  = color(244, 208, 63);
    }
    else{
      ypos = ypos - xspeed;
    }
    background(BGc);
    body_1.display();
  }
  
  
  void moveA() {
    if (xpos == 10) {
      BGc = color(155, 89, 182);
    }
    else{
      xpos = xpos - xspeed;
    }
    background(BGc);
     body_1.display();
  }
  
  
  void moveS() {
    if (ypos == height-50) {
      BGc = color(123, 36, 28);
    }
    else{
      ypos = ypos + xspeed;
    }
    background (BGc);
     body_1.display();
  }
  
  
  void moveD() {
    if (xpos == width-100) {
      BGc = color(244,139, 216);
    }
    else{
      xpos = xpos + xspeed;
    }
    background (BGc);
     body_1.display();
  }
```
En los métodos anteriores ademas de modificar la posición del cuerpo cambiando sus posiciones en el eje X y el ej Y tambien delimita los bordes que rodean al objeto, estos valores son estimaciones para que el objeto pueda observarse en el interior del espacio de trabajo por completo.
De la misma manera es en estos métodos que se realiza el cambio de color del Background, esto se realiza cambiando el valor del atributo _BGc_ que es el que define cual será el color del Background.

Por ultimo en la funcion draw_ se llaman a los metodos de movimiento del objeto, al igual se asignan las teclas "WASD" para que sean estas las que generen el movimiento del cuerpo.

```c
void draw(){
  
  body_1.display();
  if ((keyPressed == true) && (key == 'W')) {
    body_1.moveW();
  }
  if ((keyPressed == true) && (key == 'A')) {
    body_1.moveA();
  }
  if ((keyPressed == true) && (key == 'S')) {
    body_1.moveS();
  }
  if ((keyPressed == true) && (key == 'D')) {
    body_1.moveD();
  }
}
```
3.-Conclusiones:
El código resulto exitoso ya que su funcionamiento es el esperado, los metodos de movimiento mueven al objeto y todas sus partes de la manera deseada, de igual manera los "topes" funcionan correctamente en sus interacciones con el objeto, también el cambio de colores del fondo es adecuado y se mantiene en dicho color hasta que otra interacción de los métodos de movimientos sea accionada.
El funcionamiento de este código se muestra en el siguiente video:
 [Video Resultados](https://youtu.be/D6j3Ir49Dnc)
