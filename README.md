# Caos Navideño — Integración de recursos 3D (Etapa 1)

Esta entrega parte del pueblo explorable de la primera versión y reutiliza recursos del proyecto anterior.

## Cómo ejecutar

1. Conserva `index.html` y la carpeta `assets` en el mismo directorio.
2. Abre una terminal en esa carpeta.
3. Ejecuta `python -m http.server 8000`.
4. Abre `http://localhost:8000/`.

Se requiere conexión a internet para importar Three.js, GLTFLoader y SkeletonUtils desde jsDelivr. No abras el HTML mediante `file://`, porque el navegador puede bloquear la carga de modelos por CORS.

## Integración realizada

- `chef.glb` se carga mediante `GLTFLoader`.
- Se clona con `SkeletonUtils.clone` para preservar el esqueleto skinned.
- El modelo se normaliza automáticamente a una altura aproximada de 2.65 unidades.
- Se crea un `AnimationMixer` y acciones para todos los clips del GLB.
- El control cambia entre `Idle`, `Walking_A`, `Walking_Backwards` y `Running_A`; `Shift` activa correr.
- La tecla `E` o `Espacio` dispara `Interact` cuando el chef está seleccionado.
- Se reutilizan modelos GLTF de refrigerador, mostradores, estufa, tabla de cortar, plato, hamburguesa, cajas, mesa y sillas.
- El movimiento, la cámara en tercera persona y el mapa de la primera versión se conservan.

## Personajes

El inventario recibido contiene un solo modelo de personaje: `chef.glb`. Por eso, Luna (Chef) usa el modelo y las animaciones riggeadas originales. Bruno (Zorro), Nix (Robot), Rudy (Reno) y Miso (Gato) conservan los modelos provisionales construidos en el código anterior. Son personajes distintos, pero todavía no son modelos GLB de calidad final.

No se retargetearon animaciones a los otros cuatro personajes porque no hay esqueletos de destino con los que comprobar compatibilidad.

## Animaciones detectadas en chef.glb

El archivo contiene 76 clips y un skin con 41 joints. El código crea `AnimationAction` para todos los clips. Los estados de juego conectados en esta entrega son:

- `Idle`
- `Walking_A`
- `Walking_Backwards`
- `Running_A`
- `Interact`

Otros clips útiles quedan cargados y disponibles para próximas interacciones, por ejemplo `PickUp`, `Use_Item`, `Cheer`, `Jump_Full_Short`, `Jump_Full_Long`, `Sit_Chair_Idle` y `Sit_Chair_Down`.

## Recursos incluidos

La carpeta `assets` conserva los GLB/GLTF originales. Los modelos de mobiliario GLTF no contienen clips de animación ni esqueletos; se utilizan como objetos estáticos.

## Pendientes / limitaciones conocidas

- Verificar visualmente en navegador la orientación exacta del chef, escala aparente y ubicación de cada mueble; la sintaxis JavaScript fue comprobada, pero no se realizó una prueba de navegador automatizada en esta sesión.
- Añadir modelos de personaje reales para Zorro, Robot, Reno y Gato.
- Comprobar licencias antes de publicar o redistribuir. El ZIP recibido no incluye `ASSETS-LICENSE.txt`, por lo que no se afirma que las licencias estén verificadas.
- Completar colisiones precisas para todos los modelos importados y mejorar las colisiones de cámara.
- El multijugador y las mecánicas de cocina, pesca y agricultura siguen pendientes.

## Dependencias externas

Three.js `0.160.0` (módulos ES) se carga desde jsDelivr. Los modelos se sirven localmente desde `assets/`.
