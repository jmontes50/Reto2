# ☕ Reto JS — La Cafetería Asíncrona

> **Nivel:** Intermedio · **Tema:** Promesas y async/await · **Entrega:** Sin límite de tiempo

---

## Antes de empezar — Repaso rápido

Las Promesas permiten manejar operaciones que **toman tiempo** (como llamadas a una API o leer un archivo). Acá va un ejemplo sencillo para recordar la sintaxis antes de arrancar:

```js
// Crear una promesa
const esperar = (segundos) => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (segundos > 0) {
        resolve(`Esperé ${segundos} segundo(s)`);
      } else {
        reject("El tiempo no puede ser negativo");
      }
    }, segundos * 1000);
  });
};

// Encadenar promesas con .then() y .catch()
esperar(2)
  .then(mensaje => {
    console.log(mensaje);         // "Esperé 2 segundo(s)"
    return esperar(1);            // devuelve otra promesa
  })
  .then(mensaje => {
    console.log(mensaje);         // "Esperé 1 segundo(s)"
  })
  .catch(error => {
    console.error(error);
  });
```

> 💡 Notá que cada `.then()` recibe el valor resuelto del paso anterior, y `.catch()` captura cualquier error de la cadena.

Ahora tu turno. ¡A construir la cafetería!

---

## Contexto

Sos el desarrollador del sistema de pedidos de una cafetería. El dueño quiere automatizar el flujo: desde que el cliente pide hasta que el barista entrega el café. Cada paso **tarda tiempo** y puede **fallar** (ingredientes agotados, máquina rota, etc.).

---

## Paso 1 — Recibir el pedido

Creá una función `recibirPedido` que reciba el nombre de un producto (string) y retorne una **Promesa** que:

- Se **resuelva** con el mensaje `"Pedido recibido: <producto>"` luego de **3 segundos**.
- Se **rechace** con `"No tenemos <producto> en el menú"` si el producto no está en esta lista:

```js
const menu = ["espresso", "cappuccino", "latte", "americano"];
```

**Pseudocódigo:**

```
función recibirPedido(producto):
  retornar nueva Promesa:
    esperar 3 segundos, luego:
      si producto está en menu → resolver con "Pedido recibido: <producto>"
      si no                   → rechazar con "No tenemos <producto> en el menú"
```

### ✅ ¿Cómo saber si está bien?

- Al llamar la función con un producto válido, la consola debería mostrar el mensaje **después de ~3 segundos**.
- Al llamar con un producto inválido, debería aparecer el error (también luego de ~3 segundos).
- Si el mensaje aparece instantáneo, algo está mal con el `setTimeout`.

---

## Paso 2 — Preparar el café

Creá una función `prepararCafe` que reciba el mensaje resuelto del paso anterior y retorne una **Promesa** que:

- Se **resuelva** con `"☕ Café listo: <producto>"` luego de **3 segundos**.
- Se **rechace** con `"La máquina está rota, no se pudo preparar el café"` con un **20% de probabilidad**.

> 💡 Tip: `Math.random()` devuelve un número entre 0 y 1. Pensá cómo usarlo para que algo ocurra el 20% de las veces.

**Pseudocódigo:**

```
función prepararCafe(mensajePrevio):
  retornar nueva Promesa:
    esperar 3 segundos, luego:
      si número aleatorio indica falla (20%) → rechazar con mensaje de error
      si no                                  → resolver con "☕ Café listo: <producto>"
```

> 💡 El `<producto>` lo podés extraer del `mensajePrevio` que llega como parámetro.

### ✅ ¿Cómo saber si está bien?

- Encadenando ambas funciones con `.then()`, el tiempo total debería ser **~6 segundos**.
- Si ejecutás el código varias veces, en algún momento debería aparecer el error de la máquina — si nunca falla o siempre falla, revisá la lógica del porcentaje.

---

## Paso 3 — Entregar el pedido con async/await

Creá una función `async` llamada `procesarPedido` que orqueste todo el flujo:

1. Llamar a `recibirPedido`.
2. Pasar el resultado a `prepararCafe`.
3. Imprimir el mensaje final: `"✅ Entregado: <mensaje>"`.
4. Manejar cualquier error e imprimirlo como: `"❌ Error: <mensaje>"`.

**Pseudocódigo:**

```
función async procesarPedido(producto):
  intentar:
    resultado1 = await recibirPedido(producto)
    resultado2 = await prepararCafe(resultado1)
    imprimir "✅ Entregado: " + resultado2
  si hay error:
    imprimir "❌ Error: " + error
```

### ✅ ¿Cómo saber si está bien?

- Probalo con un producto del menú y con uno que no esté.
- El flujo exitoso debería tardar **~6 segundos** en total.
- En ningún caso el programa debería "explotar": siempre tiene que terminar con `✅` o `❌`.
- Si usaste `.then()` dentro de `procesarPedido`, reescribí esa parte — el objetivo es practicar `async/await`.

---

## 📦 Entrega

El reto se entrega de una de las siguientes dos formas:

**Opción A — Repositorio:**
- Subí tu solución a un repositorio público en GitHub, GitLab o similar.
- Asegurate de que el repo tenga al menos un archivo `.js` con tu código y un `README.md` breve explicando cómo ejecutarlo.
- Compartí el link del repositorio.

**Opción B — Archivo ZIP:**
- Comprimí la carpeta del proyecto en un `.zip`.
- El archivo debe contener tu código `.js` y un `README.md` breve explicando cómo ejecutarlo.
- Enviá el archivo por el medio que indique el/la docente.

> ⚠️ No se aceptan capturas de pantalla ni código pegado en un mensaje. El código tiene que poder ejecutarse.

---

## Criterios de evaluación

| Criterio | Descripción |
|---|---|
| ✅ Promesas bien construidas | Uso correcto de `new Promise`, `resolve` y `reject` |
| ✅ Demoras con `setTimeout` | Cada operación simula 3 segundos de espera |
| ✅ async/await | Flujo asíncrono legible, sin `.then()` en el Paso 3 |
| ✅ Manejo de errores | `try/catch` cubre todos los casos posibles |
| ✅ Entrega correcta | Repo o ZIP con código ejecutable y README |

---

## Reglas

- Solo JavaScript puro, sin librerías externas.
- Todo el output va a la **consola** (`console.log`).
- No uses `.then()` en el Paso 3.

---

*¡Buena suerte, barista! ☕*
