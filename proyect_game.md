# README - Proyecto de Videojuego en Python Básico estilo MMO

## Objetivo
Desarrollar un videojuego en **Python básico**, inspirado en la lógica de un **MMO**, pero hecho en consola.

No será un MMO real en línea, sino una **simulación de un MMORPG** donde el jugador pueda:
- crear un personaje
- elegir una clase
- combatir enemigos
- ganar experiencia
- subir de nivel
- conseguir objetos
- completar misiones
- avanzar por zonas del mapa

## Fecha de exposición
**La exposición del proyecto será el viernes.**

Cada equipo debe explicar:
- la idea general del juego
- la estructura de datos que usaron
- las funciones principales
- cómo organizaron el flujo del juego
- los extras que añadieron

---

# Idea general del proyecto

El juego será una experiencia tipo MMO en consola.  
El jugador comenzará creando su personaje y avanzará por distintas zonas enfrentando enemigos, completando misiones y mejorando sus estadísticas.

Aunque sea en consola, debe sentirse como un juego de rol con progreso.

---

# Mecánicas principales del juego

## 1. Creación de personaje
El jugador debe poder crear su personaje al inicio.

### Debe incluir:
- nombre del personaje
- elección de clase
- estadísticas iniciales

### Clases sugeridas:
- Guerrero
- Mago
- Arquero

Cada clase puede tener diferencias simples en:
- vida
- ataque
- defensa
- curación

---

## 2. Sistema de estadísticas
El personaje debe tener atributos básicos.

### Ejemplo de atributos:
- vida
- ataque
- defensa
- nivel
- experiencia
- oro

---

## 3. Sistema de zonas
El mundo puede dividirse en zonas, como si fueran mapas de un MMO.

### Ejemplo:
- Aldea inicial
- Bosque oscuro
- Cueva enemiga
- Castillo final

Cada zona puede tener:
- enemigos distintos
- dificultad diferente
- recompensas
- misiones

---

## 4. Sistema de combate
El jugador se enfrenta a enemigos por turnos.

### Acciones posibles:
- atacar
- defender
- usar poción
- huir

El enemigo también responde con acciones automáticas simples.

---

## 5. Sistema de experiencia y niveles
Cuando el jugador gana combates o completa misiones, recibe experiencia.

Cuando acumula suficiente experiencia:
- sube de nivel
- mejora sus estadísticas
- desbloquea zonas más difíciles

---

## 6. Sistema de inventario
El jugador puede guardar objetos en una lista o diccionario.

### Objetos posibles:
- pociones
- armas
- armaduras
- llaves
- objetos de misión

---

## 7. Sistema de misiones
El jugador puede recibir tareas para completar.

### Ejemplos:
- derrotar 3 enemigos
- recolectar 2 objetos
- llegar a una zona
- vencer a un jefe

Cada misión debe dar:
- experiencia
- oro
- objetos

---

## 8. Tienda
Puede existir una tienda básica para comprar o vender objetos.

### Opciones:
- comprar pociones
- mejorar arma
- vender objetos

---

## 9. Condición de victoria o progreso
Como en un MMO, el juego puede no tener un final inmediato, pero sí una meta principal.

### Ejemplos:
- llegar al nivel 5
- derrotar al jefe final
- completar todas las misiones
- desbloquear todas las zonas

---

# Estructura de datos sugerida

## Ejemplo principal
```text

"nombre": "Arthas",
"clase": "Guerrero",
"vida": 120,
"vida_max": 120,
"ataque": 18,
"defensa": 10,
"nivel": 1,
"experiencia": 0,
"oro": 50,
"inventario": ["Pocion pequeña"],
"zona_actual": "Aldea inicial"