# DOCUMENTACIÓN DEL PROYECTO

**Alumno:** Mariana Dolores Valenzuela Ibarra
**Semestre:** 6to
**Grupo:** BVPG
**Profesor:** Jose Christian Romero Hernández
**Nombre del Proyecto:** Desarrollo de Videojuegos con Mecánicas de Escape y Carreras usando JavaScript, Node.js y Blender

## Contenido

1. [INTRODUCCIÓN](#introducción)
2. [OBJETIVOS](#objetivos)
3. [JUSTIFICACIÓN](#justificación)
4. [TECNOLOGÍAS UTILIZADAS](#tecnologías-utilizadas)
5. [DESARROLLO DEL PROYECTO](#desarrollo-del-proyecto)
6. [IMPACTO Y APLICACIONES](#impacto-y-aplicaciones)
7. [CONCLUSIONES](#conclusiones)

### Documentación del Proyecto: CBTIS Escape (Juego 1)

1. [Resumen](#resumen)
2. [Historia y Mundo](#historia-y-mundo)
3. [Jugabilidad](#jugabilidad)
4. [Gráficos y Estilo Visual](#gráficos-y-estilo-visual)
5. [Sonido y Música](#sonido-y-música)
6. [Inteligencia Artificial (IA)](#inteligencia-artificial-ia)
7. [Tecnología y Herramientas](#tecnología-y-herramientas)
8. [Plan de Desarrollo](#plan-de-desarrollo)
9. [Riesgos y Planes de Contingencia](#riesgos-y-planes-de-contingencia)

### Documentación del Proyecto: Car Racing Park (Juego 2)

1. [Resumen](#resumen-1)
2. [Características Principales](#características-principales)
3. [Jugabilidad](#jugabilidad-1)
4. [Gráficos y Estilo Visual](#gráficos-y-estilo-visual-1)
5. [Sonido y Música](#sonido-y-música-1)
6. [Backend y Tecnología](#backend-y-tecnología)
7. [Plan de Desarrollo](#plan-de-desarrollo-1)
8. [Riesgos y Planes de Contingencia](#riesgos-y-planes-de-contingencia-1)

---

## 1. INTRODUCCIÓN

Este documento describe el desarrollo de dos videojuegos creados en JavaScript: uno con mecánicas de escape ambientado en un entorno escolar (CBTIS Escape) y otro centrado en carreras de autos en un parque (Car Racing Park). Ambos juegos buscan combinar gráficos, interacción y lógica de juego mediante el uso de herramientas como Node.js, Three.js y Blender. El objetivo principal es aplicar los conocimientos adquiridos en programación y diseño para crear experiencias de juego innovadoras y entretenidas.

## 2. OBJETIVOS

* Diseñar y desarrollar dos videojuegos funcionales con fines educativos y recreativos.
* Implementar mecánicas de juego atractivas utilizando tecnologías modernas.
* Fomentar el trabajo en equipo y la creatividad en el diseño de niveles y personajes.
* Documentar detalladamente el proceso técnico y artístico del desarrollo.

## 3. JUSTIFICACIÓN

Los videojuegos son una industria en constante expansión. Al desarrollar juegos desde cero, se refuerzan habilidades técnicas como la programación y el diseño 3D, además de fomentar la creatividad. Estos proyectos ofrecen una oportunidad para aplicar de manera práctica los conocimientos adquiridos en el aula, preparando al estudiante para enfrentar desafíos tanto en el ámbito laboral como académico.

## 4. TECNOLOGÍAS UTILIZADAS

* **JavaScript:** Lenguaje principal para la lógica de los juegos.
* **Node.js:** Backend y manejo de datos del usuario.
* **Three.js:** Gráficos 3D para ambientes y personajes.
* **Blender:** Modelado y animación de escenarios y objetos.
* **Visual Studio Code:** Entorno de desarrollo.

## 5. DESARROLLO DEL PROYECTO

### 5.1 CBTIS Escape

Es un juego en tercera persona que combina sigilo, resolución de acertijos y exploración. La historia se desarrolla en un centro educativo, donde el jugador debe escapar de una situación de emergencia, evitando enemigos y ayudando a sus compañeros atrapados

### 5.2 Car Racing Park

Es un juego de carreras de autos con vista en tercera persona. El jugador controla un coche a través de pistas dentro de un parque, recolectando monedas y evitando obstáculos. El objetivo es lograr la mayor cantidad de puntos posible.

## 6. IMPACTO Y APLICACIONES

Ambos videojuegos tienen un gran potencial para ser utilizados como herramientas educativas en ferias de ciencia o eventos escolares. Fomentan el pensamiento lógico, la planificación, el diseño y el trabajo en equipo. Además, su desarrollo refuerza habilidades clave necesarias en la industria del software interactivo y del entretenimiento.

## 7. CONCLUSIONES

Los avances alcanzados en el desarrollo de los videojuegos demuestran un dominio sólido de JavaScript, herramientas de modelado y frameworks de desarrollo. Durante el proceso, se adquirieron buenas prácticas de diseño, resolución de problemas y optimización de código. Estos proyectos marcan el inicio de una posible carrera profesional en el desarrollo de software interactivo.
---

## Documentación del Proyecto: CBTIS Escape (Juego 1)

### 1. Resumen

* **Nombre:** CBTIS Escape
* **Género:** Aventura, Acción, Sigilo
* **Plataforma:** Android
* **Lenguaje:** JavaScript
* **Herramientas:** Three.js, Blender, Node.js

### 2. Historia y Mundo

El protagonista es un estudiante que queda atrapado en su escuela después de un misterioso ataque de secuestradores. Mientras se oculta y resuelve acertijos para escapar, va descubriendo secretos ocultos de la institución. El jugador recorrerá aulas, pasillos y áreas ocultas, interactuando con otros personajes y enfrentando decisiones clave que determinarán el curso de la historia.

### 3. Jugabilidad

* **Modo Historia:** Niveles estructurados por zonas (laboratorio, dirección, pasillos).
* **Mecánicas:** Movimiento libre, resolver acertijos, evitar enemigos, recoger objetos.
* **Controles:** Touch en móviles.
* **Cámara:** Tercera persona, con opción de rotación.

### 4. Gráficos y Estilo Visual

* Estilo semi-realista.
* Escenarios modelados en Blender.
* Animaciones básicas de personajes.
* Iluminación ambiental ajustada para transmitir suspenso.

### 5. Sonido y Música

* Música de fondo dinámica según el progreso.
* Efectos de pasos, puertas, alertas.
* Voces sintetizadas para algunos personajes secundarios.

### 6. Inteligencia Artificial (IA)

* Enemigos con ruta predefinida que reaccionan al sonido del jugador.
* Personajes secundarios que ofrecen ayuda si se les encuentra.

### 7. Tecnología y Herramientas

* JavaScript y Three.js para lógica y renderizado.
* Blender para modelado.
* Node.js para manejar interacciones avanzadas y guardar progreso.

### 8. Plan de Desarrollo

* **Fase 1:** Diseño de historia y mapas.
* **Fase 2:** Programación del movimiento y lógica básica.
* **Fase 3:** Implementación de enemigos y acertijos.
* **Fase 4:** Optimización y exportación a Android.

### 9. Riesgos y Planes de Contingencia

* **Riesgo:** Fallos de compatibilidad en móviles.

  * **Solución:** Pruebas en dispositivos variados.
* **Riesgo:** Exceso de carga gráfica.

  * **Solución:** Optimización de polígonos y texturas.

---

## Documentación del Proyecto: Car Racing Park (Juego 2)

### 1. Resumen

* **Nombre:** Car Racing Park
* **Género:** Carreras arcade
* **Plataforma:** Android
* **Tecnologías:** JavaScript, Three.js, Node.js, Blender

### 2. Características Principales

* Carreras contrarreloj.
* Recolección de monedas.
* Mecánicas de salto y obstáculos.

### 3. Jugabilidad

* Controles de dirección, freno y aceleración.
* Pistas con curvas, saltos y obstáculos móviles.
* Sistema de puntuación por velocidad y monedas recogidas.

### 4. Gráficos y Estilo Visual

* Estilo colorido y caricaturesco.
* Autos y pista modelados en Blender.
* Efectos de partículas al chocar o derrapar.

### 5. Sonido y Música

* Música energética durante la carrera.
* Sonido de motor, monedas y colisiones.

### 6. Backend y Tecnología

* Node.js para guardar puntajes.
* JavaScript para lógica de física y movimiento.

### 7. Plan de Desarrollo

* **Fase 1:** Modelado y diseño de pista.
* **Fase 2:** Programación de movimiento y física.
* **Fase 3:** Incorporación de obstáculos y sistema de puntos.
* **Fase 4:** Exportación para Android y pruebas.

### 8. Riesgos y Planes de Contingencia

* **Riesgo:** Colisiones inestables.

  * **Solución:** Ajuste manual de la física.
* **Riesgo:** Mal rendimiento en móviles.

  * **Solución:** Reducción de texturas y pruebas constantes.

## CÓDIGOS DEL PROYECTO

---

### CBTIS ESCAPE - Código principal

#### 1. Estructura del archivo principal (main.js)

```js
import * as THREE from 'three';

let scene, camera, renderer, player, enemies = [];

init();
animate();

function init() {
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x202020);

  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
  camera.position.set(0, 1.6, 3);

  renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  document.body.appendChild(renderer.domElement);

  const light = new THREE.AmbientLight(0xffffff, 0.8);
  scene.add(light);

  const geometry = new THREE.BoxGeometry(1, 1.8, 1);
  const material = new THREE.MeshStandardMaterial({ color: 0x00ff00 });
  player = new THREE.Mesh(geometry, material);
  player.position.set(0, 0.9, 0);
  scene.add(player);

  createEnemies();
  setupControls();
}

function animate() {
  requestAnimationFrame(animate);
  updateEnemies();
  renderer.render(scene, camera);
}
```

#### 2. Movimiento del jugador (controls.js)

```js
function setupControls() {
  document.addEventListener('keydown', (e) => {
    switch (e.key) {
      case 'w': player.position.z -= 0.1; break;
      case 's': player.position.z += 0.1; break;
      case 'a': player.position.x -= 0.1; break;
      case 'd': player.position.x += 0.1; break;
    }
  });
}
```

#### 3. Enemigos con rutas simples (enemies.js)

```js
function createEnemies() {
  const enemyMaterial = new THREE.MeshStandardMaterial({ color: 0xff0000 });

  for (let i = 0; i < 3; i++) {
    const enemy = new THREE.Mesh(new THREE.BoxGeometry(1, 1.8, 1), enemyMaterial);
    enemy.position.set(i * 3, 0.9, -5);
    enemy.direction = 1;
    enemies.push(enemy);
    scene.add(enemy);
  }
}

function updateEnemies() {
  enemies.forEach((enemy) => {
    enemy.position.x += 0.05 * enemy.direction;
    if (enemy.position.x > 3 || enemy.position.x < -3) enemy.direction *= -1;
  });
}
```

---

### CAR RACING PARK - Código principal

#### 1. Estructura del juego (game.js)

```js
let car, track;
let speed = 0;

function initGame() {
  // Setup básico
  scene = new THREE.Scene();
  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
  renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  document.body.appendChild(renderer.domElement);

  // Luz y cámara
  const light = new THREE.DirectionalLight(0xffffff, 1);
  light.position.set(10, 10, 10);
  scene.add(light);
  camera.position.set(0, 5, -10);
  camera.lookAt(0, 0, 0);

  // Carro
  const carGeo = new THREE.BoxGeometry(1, 0.5, 2);
  const carMat = new THREE.MeshStandardMaterial({ color: 0x00aaff });
  car = new THREE.Mesh(carGeo, carMat);
  scene.add(car);

  // Pista
  const trackGeo = new THREE.PlaneGeometry(50, 100);
  const trackMat = new THREE.MeshStandardMaterial({ color: 0x333333 });
  track = new THREE.Mesh(trackGeo, trackMat);
  track.rotation.x = -Math.PI / 2;
  scene.add(track);

  document.addEventListener('keydown', handleCarControls);
  animateGame();
}

function animateGame() {
  requestAnimationFrame(animateGame);
  car.position.z -= speed;
  renderer.render(scene, camera);
}
```

#### 2. Control del carro (carControls.js)

```js
function handleCarControls(e) {
  switch (e.key) {
    case 'ArrowUp': speed = 0.2; break;
    case 'ArrowDown': speed = -0.1; break;
    case 'ArrowLeft': car.position.x -= 0.3; break;
    case 'ArrowRight': car.position.x += 0.3; break;
  }
}
```

#### 3. Recolección de monedas (coins.js)

```js
let coins = [];

function spawnCoins() {
  const coinGeo = new THREE.CylinderGeometry(0.3, 0.3, 0.1, 32);
  const coinMat = new THREE.MeshStandardMaterial({ color: 0xffff00 });

  for (let i = 0; i < 10; i++) {
    const coin = new THREE.Mesh(coinGeo, coinMat);
    coin.position.set(Math.random() * 10 - 5, 0.1, -Math.random() * 80);
    coins.push(coin);
    scene.add(coin);
  }
}

function checkCoinCollision() {
  coins.forEach((coin, index) => {
    if (coin.position.distanceTo(car.position) < 1) {
      scene.remove(coin);
      coins.splice(index, 1);
      console.log('¡Moneda recogida!');
    }
  });
}
```

#### 4. app  (app.js)

```js
import React from 'react';
import {Alert,TouchableOpacity, StyleSheet, ImageBackground,Text, View,Dimensions,Animated,Image } from 'react-native';
import Enemy from './app/components/Enemy'
export default class App extends React.Component {
    constructor(props){
        super(props)
        this.state={
            movePlayerVal : new Animated.Value(90),
            playerSide : 'left',
            score : 0 ,
            color: require('./app/img/ennemy1.png'),
            moveEnemyval: new Animated.Value(0),
            enemyStartposX : 90 ,
            enemySide: 'left',
            enemySpeed : 4200,

            gameOver : false
        }

    }

  componentDidMount= ()=>{
      this.animatedEnemy();
  }
  animatedEnemy= ()=>{
      this.state.moveEnemyval.setValue(-100)
      var windowH = Dimensions.get('window').height

      var r = Math.floor(Math.random()*2)+1
      if(r==2){
        r=90
        this.setState({enemySide: 'left'})
      }else{
        
        r= Dimensions.get('window').width - 160
        this.setState({enemySide:'right'})
      }
      this.setState({enemyStartposX : r})
      var refreshIntervalId

      refreshIntervalId= setInterval(()=>{
        
        if (this.state.moveEnemyval._value >  windowH - 280
        && this.state.movePlayerVal._value < windowH - 180
            && this.state.playerSide == this.state.enemySide
        ){
            clearInterval(refreshIntervalId)
            this.setState({ gameOver: true });
            this.gameOver()
          }
      },50)
       
      setInterval(()=>{
        this.setState({enemySpeed: this.state.enemySpeed -50 })
      },7000)

      //animate the enemy
      Animated.timing(
        this.state.moveEnemyval ,
          {
             toValue : Dimensions.get('window').height
            ,duration: this.state.enemySpeed
          }
      ).start(event => {
          if(event.finished && this.state.gameOver == false){
          clearInterval(refreshIntervalId)
          this.setState({score: ++this.state.score  })
          this.carColorChange()
          this.animatedEnemy()
            }
      })

    }

    gameOver(){
      Alert.alert("you lose !!")
    }

  //car color variabel
  carColorChange(){
      var color = Math.floor(Math.random()*2)+1
      if(color==2){
        this.state.color= require('./app/img/ennemy1.png')
      }else{
          this.state.color= require('./app/img/ennemy2.png')
      }
  }
  render() {

    return (
      <ImageBackground source={require('./app/img/back.png')} style={styles.container}>
          <View style={{flex:1,marginTop:Dimensions.get('window').height-
              (Dimensions.get('window').height-20)}}>
              <View style={styles.points}>
                  <Text style={{fontWeight:'bold',alignContent:'center',color:"#fff"}}>Score: </Text>

                  <Text style={{color:'white',fontSize:30}}>{this.state.score}</Text>
              </View>
          </View>
          <Animated.Image source={require('./app/img/player.png')} style={[styles.player ,
              {paddingBottom: 20,transform:[
                  {translateX:this.state.movePlayerVal}
                  ]}]} />
          <Enemy
            enemyImg ={this.state.color}
            enemyStartposX={this.state.enemyStartposX}
            moveEnemyval={this.state.moveEnemyval}
          />


          <View style={styles.controls}>
              <TouchableOpacity onPress={()=> this.movePlayer('left')}>
             <Image  source={require('./app/img/gauche.png')} style={styles.left}/>
              </TouchableOpacity>

                  <View style={{width:30}}/>
          <TouchableOpacity onPress={()=> this.movePlayer('right')}>
              <Image  source={require('./app/img/droite.png') }style={styles.right}/>
          </TouchableOpacity>
          </View>

      </ImageBackground>
    );
  }
  movePlayer(direction){
     
      if (direction =='right'){
        this.setState({playerSide:'right'})
        Animated.spring(
             this.state.movePlayerVal,
            {
                toValue: Dimensions.get('window').width - 160 ,
                tension : 120,
         }
        ).start()
      }else if (direction=='left'){
          this.setState({playerSide:'left'})
          Animated.spring(
              this.state.movePlayerVal,
              {
                  toValue: 90 ,
                  tension : 120,
              }
          ).start()
      }


     
  }

}

const styles = StyleSheet.create({
    left :{
      width: 80,
      height: 50,
    },
    right:{
      width: 80,
      height: 50,
    },
    controls:{
      paddingTop:20,
      flexDirection:'row',
      alignItems: 'center',
      alignContent: "center",
      justifyContent:'center'


    },
    player: {
     width: 70,
        height: 100,
        position:'absolute',
        zIndex: 1,
        bottom:50,
        resizeMode:'stretch',

   } ,
   container: {
    flex: 1,
    width: Dimensions.get('window').width,
    height: Dimensions.get('window').height,
    position:'relative',
  },
   points:{
    width:160,
    height:80,
    backgroundColor:"transparent",
    flexDirection:'column',
    paddingLeft:5,
   }
});

```

#### 5. app.Test (apptest.js)

```js
import React from 'react';
import App from './App';

import renderer from 'react-test-renderer';

it('renders without crashing', () => {
  const rendered = renderer.create(<App />).toJSON();
  expect(rendered).toBeTruthy();
});
```

# IMAGENES DEL JUEGO
## calle

 ![calle.png.jpg](https://www.dropbox.com/scl/fi/cl6i0pfjvp1ctxytk6qtt/calle.png.jpg?rlkey=68ppu9tqes1keluw345pl4sww&dl=0&raw=1)
 
## carro
 
 ![carroprin1.png](https://www.dropbox.com/scl/fi/ouvp3ittcyxqi7qlus34z/carroprin1.png?rlkey=6t8gavhyv1qojuu11dh8syglx&dl=0&raw=1)
 
## enemigo 1

![enemigo1.png](https://www.dropbox.com/scl/fi/qzbft8krce1m5ht5znseg/enemigo1.png?rlkey=6axm2ou8k3gllmlo9ukt2025y&dl=0&raw=1)
 
 ## enemigo 2
 
 ![Captura_de_pantalla_2025-05-06_104135-removebg-preview.png](https://www.dropbox.com/scl/fi/1gcg7wlbaqoasxo7baqbc/Captura_de_pantalla_2025-05-06_104135-removebg-preview.png?rlkey=1l74sh3ny4ckcex73zz64jydu&dl=0&raw=1)
 
## botones

![botones.png.png](https://www.dropbox.com/scl/fi/y61rsxs3e6ed5m58hezir/botones.png.png?rlkey=jqobb4s18ws16jywdsofua936&dl=0&raw=1)

