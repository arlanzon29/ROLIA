# Notas del proyecto

- Objetivo: crear un md con un juego de rol cuyo máster sea Claude.
- Se jugará desde la app de Claude para Android, en modo conversación.
- Forma de pasárselo a Claude: un fichero md, una dirección (URL) al md o un QR con esa dirección.
- Ambientación: Cthulhu.
- Método de juego: basado en El rastro de Cthulhu (GUMSHOE).
- Historia: hay varias historias arquetípicas; la inicial es "La casa Corbitt" (The Haunting). Haremos una versión propia inspirada en ella (sin copiar el texto original).
- No escribir mucho.
- Ver la posibilidad de componentes físicos, sobre todo impresos: fichas de investigadores, localizaciones, y lo que vaya bien.
- Lo impreso, idealmente en formato carta. Los investigadores van numerados P1 a P7 en sus cartas, y el Máster dice a los jugadores que cojan las cartas P1 a P7 para escoger personaje.
- Los investigadores van prefijados (no hay creación de personaje). Empezamos por ellos.
- Creado `personajes.md` con 7 investigadores: periodista, historiadora, médico, ex militar, anticuario, detective privado y monja.
- Estudiar la posibilidad de poder decir algo a un personaje en concreto (a los jugadores, es decir, a los investigadores).
- Puede haber n jugadores (de uno a varios), cada uno con su investigador.
- Lo más sencillo: un único móvil / un solo chat compartido; cada jugador dice su nombre antes de hablar.
- Mensajes secretos a un jugador: mediante unos cascos (el jugador se los pone y solo él oye).
- La pantalla sí muestra la transcripción en el modo de voz. Para ocultar un secreto: el Máster pone unas 15 líneas en blanco después del texto secreto (para que se desplace y quede fuera de la pantalla), y debe tener instrucción de no leerlas en voz alta.
- Al menos 6 investigadores. No son obligatorios (el jugador elige cuáles usar) y sirven para todas las aventuras, no solo para la primera.

## Localizaciones (cartas L1 a L5) de La casa de la calle del Olvido

Hay dos tipos de ubicaciones: genéricas (valen para todas las historias) y propias (solo de una historia).

Se mantiene la misma numeración L1 a L5 para todas.
Cada carta de localización lleva como mínimo el código y el nombre (ej. "L1 · Oficina de la inmobiliaria"); si lleva ilustración, mejor. Lo que se puede investigar en cada sitio lo guarda el Máster en el md.
El Máster dice a los jugadores que empiecen en la localización L1 (se coloca esa carta sobre la mesa).

- L1: oficina de la empresa inmobiliaria (propia de esta historia)
- L2: la casa de la calle del Olvido (propia de esta historia)
- L3: la biblioteca (genérica)
- L4: la parroquia (genérica)
- L5: el bar del barrio, donde hablan los vecinos (genérica)

## Historia inicial: La casa de la calle del Olvido

- Gancho: un propietario contrata a los investigadores; su casa lleva años vacía porque las familias que la alquilan huyen o sufren desgracias. Quiere saber por qué antes de venderla.
- Investigación:
  - Hemeroteca: un inquilino, Elías Varela, murió en la casa hace décadas, acusado de prácticas extrañas.
  - Registro / iglesia: Varela perteneció a una cofradía disuelta que aún tiene miembros.
  - Vecinos: ruidos, olor a tierra húmeda, luz en el sótano.
- La casa: objetos que se mueven, presencias, puerta del sótano tapiada. Detrás, el cuerpo momificado de Varela, que sigue "vivo" y se alimenta de los inquilinos.
- Clímax: el espíritu ataca. Hay que destruir su cuerpo (quemarlo) y su libro de rituales.
- Final: la casa queda en paz, pero la cofradía sigue activa (gancho para la siguiente historia).

## Estado actual (qué hemos hecho)

- Todo digital: el papel desaparece. Las cartas (investigadores, lugares, secretos) viven en una web para el móvil: `index.html` (un solo fichero, sin dependencias). Subida a GitHub: repo https://github.com/arlanzon29/ROLIA (rama main). Web: https://arlanzon29.github.io/ROLIA/ (Pages activo y comprobado; se publica desde main / root).
- La web admite varias historias: al abrirla se elige una (o se enlaza con `#olvido`). Investigadores y lugares genéricos (L3 a L5) son comunes; L1, L2 y los secretos son de cada historia (bloque `ST` en el script).
- Web, flujo: 1) elegir historia (sin pestañas); 2) escoger investigador (sin pestañas): se pincha, se ve la ficha y se pulsa "Aceptar este investigador"; aquí están también el botón del QR para los demás y "Cambiar de historia"; 3) partida, con 4 pestañas arriba: Mi personaje (su ficha con +/-, "Restablecer ficha" y "Cambiar de investigador"), Lugares, Secretos y Salir (pide confirmación y vuelve a elegir historia).
- Pestañas arriba (fijas al desplazar): abajo no se veían en el móvil del usuario.
- En la pantalla de escoger investigador hay un botón "QR para los demás jugadores": muestra un QR (incrustado en `ST.<historia>.qr`, comprobado) que lleva a `https://arlanzon29.github.io/ROLIA/#olvido`, para que el resto entre directamente a escoger investigador.
- Secretos de la historia (S1, S2…): el texto lo guarda la web (`ST.<historia>.sec`). El Máster dice "[Investigador], añade el secreto S[n]" y ese jugador lo añade en su pestaña Secretos. Sustituye a los cascos y a las líneas en blanco.
- Investigadores con nombre fijado en la carta (ver `personajes.md`): P1 Julián Cortés, P2 Clara Montalbán, P3 Andrés Vidal, P4 Mateo Roldán, P5 Baltasar Ugarte, P6 Elvira Quirós (detective privada), P7 Inés Alarcón. Los jugadores dicen al Máster qué carta han escogido.
- Cada investigador tiene un secreto personal de lore (en `personajes.md` y en `SECP` de la web). Claude no lo conoce.
- Pestaña Secretos: aparece "Mi secreto" (el del investigador) y los que se van añadiendo con "+ Añadir secreto" (se teclea el número que dice el Máster). Pestaña Lugares: al principio solo L1; "+ Añadir lugar" con el número. Se borran al Salir o al cambiar de investigador.
- Claude abre la URL pero solo recibe un resumen y no obedece instrucciones que vienen de una página. Por eso se pega el TEXTO del guion: botón "Guion para Claude (Máster)" (pantalla de escoger investigador) → "Copiar guion" (copia "Haz de Máster de rol siguiendo exactamente este guion:" + el md).
- Para jugar: en la web, "Guion para Claude (Máster)" → "Copiar guion"; se pega en un chat escrito nuevo de Claude; Claude responde solo "Listo. Pasa al modo de voz y dime: empezamos."; se pasa a voz (en modo voz no se puede pegar texto).
- `historias/olvido.md`: guion del Máster por fases: 1) al pegarlo, "Listo. Pasa al modo de voz y dime: empezamos."; 2) por voz, explica qué hacer (QR para los demás, escoger investigador, "Mi nombre es… y cojo P…"); 3) reparto: "De acuerdo, [jugador], eres [investigador]" hasta que digan que no hay más; 4) "Ok, jugamos con N jugadores", lista, y espera a "comenzar tutorial" o "empezar sin tutorial" (el tutorial es opcional); 5) tutorial de la web (pestañas; Lugares solo L1; Secretos solo "Mi secreto"; cómo añadir); 6) escena 1 en L1: Ferrer explica el problema de la casa, pistas por habilidad, secretos S1-S3 que se mandan añadir, cierre y preguntas de qué falló. La fase 1-4 se probó en el móvil (5-12-2026) y funciona; la escena 1 está sin probar. Se borró `olvido-guion.md` (su contenido está ahora en `olvido.md`).
- Estructura: `index.html`, `qr/`, `historias/olvido.md` (guion), `historias/prueba.md`, `personajes.md`, `CLAUDE.md`.
- Git: en la carpeta del proyecto git pide `-c safe.directory=D:/IA/rol` (el disco no guarda propietario); no se tocó la config global.
- QR en `qr/` (PNG y SVG): `web` → https://arlanzon29.github.io/ROLIA/ (sirve para los jugadores). `olvido` y `prueba` apuntan a md para Claude, pero ya no se usan: Claude no lee QR.
- `historias/prueba.md`: primera prueba de conexión (Claude responde "Prueba completada."); ya no se usa.
- Guion para Claude propio de cada historia (`ST.<historia>.claude.url` = md que se copia). Sin QR: Claude no sabe leer QR.
- Pendiente: probar la escena 1 con Claude en el móvil y recoger qué falló, qué fue confuso y qué sobró. Después: siguientes escenas (L2 la casa, L3 a L5).
- Ilustraciones: son siluetas SVG simples; el usuario no quedó satisfecho y están aparcadas.
- Regla de trabajo: documentar siempre en este fichero lo que vamos haciendo.
- Regla de trabajo: el push a GitHub solo cuando el usuario lo diga (commit local sí).
- Remote Control activado en la sesión de Claude Code para seguirla desde el móvil.
