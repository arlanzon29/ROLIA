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
- L6: el hospital (genérica, añadida el 6-12-2026 tras una prueba en Claude Code: Charla mencionaba el hospital y no existía como lugar). Está en `index.html` (L6, con ilustración) y en `olvido.md` (contenido).
- Al aceptar el caso en la escena 1 aparece L2 (la casa): el Máster dice "Añadid el lugar L2" y, si hicieron el tutorial, explica cómo (Lugares, Añadir lugar, número). Anotado en `olvido.md`.
- Pruebas de la web en local: `.claude/launch.json` (configuración `web`) arranca un servidor Node en http://localhost:8080. Abrir `index.html` sin servidor (como `data:`) da fallos falsos, por ejemplo no deja entrar al juego tras escoger investigador.
- Regla (prueba del 6-12-2026): el Máster no sugiere acciones ni da pistas de qué hacer; lo investigable está en la descripción de la escena (p. ej. la secretaria se describe al inicio) y los jugadores deciden. Anotado en `olvido.md`.
- Regla (6-12-2026): el Máster no ofrece gastar puntos de investigación; solo los da si se piden. Excepción: con tutorial activado, la primera pista lo recuerda una vez. Anotado en `olvido.md`.
- Tutorial (6-12-2026, prueba en Claude Code): al explicar la ficha, el Máster indica que los puntos de investigación se gastan para obtener pistas adicionales (se piden, 1 punto por detalle extra). Anotado en `olvido.md` (fase 5).
- Fase 2 (6-12-2026, prueba): la frase "Mi nombre es… y cojo P…" no quedaba clara; ahora el Máster da un ejemplo ("Mi nombre es Ana y cojo P3") y explica qué cambiar. Anotado en `olvido.md`.
- L6 Tomás (6-12-2026, prueba): ya no dice "debajo de la cocina", solo "Está debajo." con un gesto de remover una olla; el secreto S11 lo recoge (en `SEC` de `index.html` y en `olvido.md`), para que sea información indirecta.
- Regla (6-12-2026, prueba): el secreto se asigna en el mismo momento en que se da la información, no después ni al salir del lugar. Anotado en `olvido.md` (reglas de narración, L5 y L6).
- L2 planificada y escrita en `olvido.md` (6-12-2026): la clave es una trampilla en el suelo de la cocina que da a un sótano oscuro con el espíritu de Varela. Solo se encuentra con una pista externa ("bajo la cocina"): L1 plano (Mecánica), L5 César, dueño del bar La Parada, o L6 Tomás Ibáñez. Ferrer nunca la menciona. Luz y fuego: lámpara de aceite del salón. Clímax: 3 rondas, quemar cuerpo y libro. Secretos S4 y S5 añadidos a la web (`SEC`). L5 también tiene ya contenido.
- Mapa de L2 en la web (6-12-2026): debajo de la ilustración, un plano con planta baja (recibidor, salón, cocina) y planta alta (escalera, dormitorio infantil). El sótano no sale a propósito (hay que encontrar la trampilla). Es `MAP_L2` y `ST.olvido.map` en `index.html`. La ilustración de la casa sigue sin gustar y está aparcada.
- L2, recibidor: ticket del bar del barrio con la nota "pregunta a César", que une L2 con L5 (el Máster manda añadir L5). Anotado en `olvido.md`.
- En esta historia el bar (L5) se llama "La Parada"; la carta de la web sigue siendo genérica ("El bar del barrio"). Anotado en `olvido.md`.
- Barrera de conocimiento (6-12-2026): para vencer a Varela hacen falta dos pistas: A (L3 biblioteca: quién es) y B (L4 parroquia: cómo se destruye, con fuego). Sin ambas: la primera bajada es huida con pérdida de Cordura; la segunda mata o enloquece. L3 y L4 ya tienen contenido en `olvido.md`.
- Secretos como registro de pistas (6-12-2026, a probar): S6 ruidos de abajo (no dice qué sala), S7 trampilla, S8 pista A (L3), S9 pista B (L4), S10 bar, S11 Tomás; los clave se mezclan con los de ambiente y están redactados en clave para no revelar su importancia. Textos en `SEC` de `index.html`; reglas en `olvido.md`. Los clave se dan a todos.
- Regla (6-12-2026): la información nunca es directa. Pistas y secretos van en fragmentos e impresiones; el jugador deduce. S7, S8 y S9 reescritos más velados, y L3/L4 en `olvido.md` también.
- Regla: el guion del Máster solo puede mencionar lugares que existan como carta; `olvido.md` tiene ahora la sección "Lugares disponibles".

## Historia inicial: La casa de la calle del Olvido

- Gancho: un propietario contrata a los investigadores; su casa lleva años vacía porque las familias que la alquilan huyen o sufren desgracias. Quiere saber por qué antes de venderla.
- Investigación:
  - Hemeroteca: un inquilino, Elías Varela, murió en la casa hace décadas, acusado de prácticas extrañas.
  - Registro / iglesia: Varela perteneció a una cofradía disuelta que aún tiene miembros.
  - Vecinos: ruidos, olor a tierra húmeda, luz en el sótano.
- La casa: objetos que se mueven, presencias, puerta del sótano tapiada. Detrás, el cuerpo momificado de Varela, que sigue "vivo" y se alimenta de los inquilinos.
- Clímax: el espíritu ataca. Hay que destruir su cuerpo (quemarlo) y su libro de rituales.
- Final: la casa queda en paz, pero la cofradía sigue activa (gancho para la siguiente historia).

## Historia 2: La relojería de la calle de las Ánimas (6-12-2026)

- La historia del Pozo (`pozo.md`, `ST.pozo`) se borró por orden del usuario: "borra la historia del pozo y haz una historia nueva copiando lo que hemos hecho con la calle".
- Guion en `historias/animas.md`: copia de `olvido.md` (mismas reglas, fases, barrera, cerillas, lámpara, clímax de 3 rondas y reparto de secretos S1 a S11); solo cambia la trama. En la web es `ST.animas` (enlace `#animas`, QR propio, comprobado). Mismos investigadores P1 a P7.
- Gancho: en la notaría (L1), don Eusebio Lasa lleva la herencia de una relojería en la calle de las Ánimas, 7; los herederos que viven allí huyen o envejecen de golpe (una amaneció con el pelo blanco). Pasante en lugar de secretaria.
- Anselmo Ribas, relojero de la cofradía (misma cruz invertida de ocho rayos y "Quien duerme, alimenta"), momificado en un cuarto escondido detrás del reloj de pie del taller, con su libro de cuentas (nombres y horas).
- L2: tienda, comedor (lámpara), taller (cerillas en el cajón del banco, reloj de pie) y dormitorio; mapa en la web sin el cuarto escondido. La puerta solo se encuentra con pista externa: L1 Mecánica (plano), L5 Remedios, dueña del bar El Rincón, o L6 Lucía Navas (gesto de péndulo). Ticket del bar en la tienda: une L2 con L5.
- Barrera: pista A (L3: "el relojero que no envejecía") y pista B (L4: "el cuerpo guarda la hora; el libro guarda la cuenta", ceniza, llama). Final: quemar cuerpo y libro.
- Textos de los secretos idénticos en `animas.md` y en la web (`SEC_ANIMAS`, títulos `TIT_ANIMAS`), comprobado. Probado en local (cartas, mapa, secretos, QR y "Copiar guion"); sin probar con Claude de Máster.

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
- Estructura: `index.html`, `qr/`, `historias/olvido.md` y `historias/animas.md` (guiones), `historias/prueba.md`, `personajes.md`, `CLAUDE.md`.
- Git: en la carpeta del proyecto git pide `-c safe.directory=D:/IA/rol` (el disco no guarda propietario); no se tocó la config global.
- QR en `qr/` (PNG y SVG): `web` → https://arlanzon29.github.io/ROLIA/ (sirve para los jugadores). `olvido` y `prueba` apuntan a md para Claude, pero ya no se usan: Claude no lee QR.
- `historias/prueba.md`: primera prueba de conexión (Claude responde "Prueba completada."); ya no se usa.
- Guion para Claude propio de cada historia (`ST.<historia>.claude.url` = md que se copia). Sin QR: Claude no sabe leer QR.
- Pruebas (6-12-2026): el usuario ha hecho pruebas y funciona bien (no detalló qué fases ni qué falló).
- Prueba en Claude Code (6-12-2026, el usuario jugó de Daniel/P1 con Claude de Máster en este chat): fases 2 a 5 y escena 1 funcionaron. Lo que salió: (1) el Máster no debe sugerir qué hacer ni ofrecer gastar puntos; (2) la secretaria debe describirse al principio; (3) el hospital no existía como lugar, se añadió como L6; (4) al aceptar el caso aparece L2 y, con tutorial, se explica cómo añadirlo; (5) el botón Salir usa `confirm()` y no funciona en el panel del navegador (en el móvil sin comprobar); (6) probar la web sin servidor da fallos falsos.
- Escritos en `olvido.md`: L1 (escena 1), L2 (casa con trampilla, sustos, clímax), L3 biblioteca, L4 parroquia, L5 bar La Parada (dueño César), L6 hospital (Tomás Ibáñez). Barrera de conocimiento (pistas A y B), secretos S1 a S11, información siempre indirecta.
- Sin probar: la ruta completa L1 a clímax, los secretos S6 a S11 y las reglas del clímax (rondas, tiradas, pérdidas), que son improvisadas.
- Pendiente: jugar la ruta completa, revisar la dificultad de las deducciones, comprobar Salir en el móvil, texto/ilustración de L3 a L6 en la web (sin mapa ni arte propio), y la ilustración de la casa.
- Ilustraciones: son siluetas SVG simples; el usuario no quedó satisfecho y están aparcadas.
- Regla de trabajo: documentar siempre en este fichero lo que vamos haciendo.
- Regla de trabajo: el push a GitHub solo cuando el usuario lo diga (commit local sí).
- Remote Control activado en la sesión de Claude Code para seguirla desde el móvil.
- Fallo (6-12-2026, prueba): en L2 el Máster dio S1, que es solo de la escena 1 (L1, Intuición); la línea de la trampilla citaba S1. Corregido en `olvido.md`: S1 a S3 solo en L1 y la llave de Ferrer solo si se la dio. Sin subir (push pendiente).
- Regla de reparto de secretos (S1 a S3 solo en L1); repasados todos los secretos: cada uno se da en un solo sitio. Sin subir (push pendiente).
- Regla (6-12-2026): al llegar a L2 el Máster dice que la carta del lugar tiene un mapa de la casa (`olvido.md`). Commit local, sin subir.
- Lista de secretos (6-12-2026): en vez de 'S1 · Secreto' sale un título resumen corto (S1 'La llave de Ferrer', S7 'Un suelo que suena distinto'…), en clave para no destripar. Son `TIT` (y `TIT_<historia>`) en `index.html`; también en la cabecera del secreto. Commit local, sin subir.
- Fallo (6-12-2026, prueba): el texto de S10 no recogía lo que dice César en el bar. Reescritos S10 de `olvido` (César: «Esa luz viene de debajo de la cocina») para que guarden la frase dicha. Regla: un secreto asignado al dar una pista debe contener esa pista, en las palabras del personaje. Commit local, sin subir.
- S6 (6-12-2026): reescrito para que recoja el ruido oído (pasos y arañazos) además de que viene de abajo. Commit local, sin subir.
- Fallo (6-12-2026, prueba): el Máster dio S6 investigando la cocina sin haber narrado ningún ruido. Corregido en `olvido.md`: primero narra el ruido en voz alta y solo entonces da S6. Commit local, sin subir.
- Fallo (6-12-2026, prueba): el Máster dio S8 solo a Clara siendo para todos. Regla explícita en `olvido.md`: S6 a S10 siempre para todos; S1 a S5 y S11 solo para el investigador indicado. Commit local, sin subir.
- Partida de prueba (6-12-2026, transcripción de Daniel como P2, 16 fallos del Máster y del guion). Cambios en `olvido.md` y `index.html`: (1) sección "Textos de los secretos" con S1 a S11, idénticos a la web (comprobado), para que el Máster no improvise ni mienta; (2) S9 reescrito con los fragmentos de la cofradía y una llama en el margen; (3) cerillas: en la barra de L5 y en el cajón de la cocina de L2; la lámpara solo se enciende con cerilla; (4) reglas nuevas: añadir una carta no es ir al lugar, ayuda sin decir qué hacer, el Máster tira los dados una vez, detalle extra concreto y no inventado; (5) L1: Documentación no da secretos y con 1 punto da la factura del hospital (L6); el sello de la carpeta lleva el símbolo (Lenguas/Teología/Ocultismo sin Antigüedades); la llave de Ferrer solo si se la piden con S1; (6) L3: la bibliotecaria envía a L4; L4: extra del párroco «quemarlos, más»; (7) clímax: quemar cuerpo y libro son dos acciones declaradas con su tirada; S5 solo al mirar el cuerpo; (8) la escena 1 ya no se cierra con "gracias por probarla". Sin probar de nuevo; commit local, sin subir.
- Dado (6-12-2026): la ficha del personaje (Mi personaje) tiene al final una sección Dado con un 1d6 y el botón Tirar dado; el jugador dice el número al Máster. `olvido.md`: el Máster ya no tira por ellos (regla de dados cambiada) y el tutorial lo explica en Mi personaje. Probado en local. Commit local, sin subir.
- Dado en las instrucciones (6-12-2026): `olvido.md` lo dice en la explicación (fase 2), en el tutorial (fase 5) y en la ruta sin tutorial. Commit local, sin subir.
- Partida de prueba 2 (6-12-2026, Dani como P5 Baltasar Ugarte; victoria en la ronda 2): fallos del Máster y del guion corregidos en `olvido.md`: el Máster NUNCA tira dados (el jugador usa el dado de su ficha); sustos y resistencias del clímax piden tirada al jugador; una pista solo con una habilidad que el investigador tenga; los objetos solo los del guion (no inventar cerillas ni frascos; Preparación solo da +1); si algo es ambiguo, repetir y confirmar; con un solo jugador, 'Añade el secreto' en vez de 'Todos'; lámpara apagada que se enciende con cerilla; susto grave definido (susurro en la nuca) para S4. Caminos entre lugares definidos: Ferrer→L3 si preguntan por Varela, vecino del bar→L4 si enseñan el símbolo, bibliotecaria→L4. Fuego más claro: S9 con la llama y, con 1 punto de Lenguas, «solo la llama los separa del mundo»; el padre Pablo. El párroco de L4 se llama el padre Pablo (genérico, para todas las historias). César: atractivo y simpático (petición del jugador). Antigüedades con 1 punto: plata de hace un siglo, sin iniciales. Sin probar; commit local, sin subir.
- Git (6-12-2026): todo está subido a GitHub; las notas "sin subir" de arriba ya no valen.
- Historia 2 nueva (La relojería de la calle de las Ánimas) y borrado del Pozo: subido a GitHub el 6-12-2026 por orden del usuario (commit 82ee8df).
- Fallo (7-12-2026, Android): Claude decía que el guion se cortaba en la escena de Ferrer. Causa real: la app de Claude en Android corta el texto pegado en 20.000 caracteres (el corte caía justo ahí, en "calle del Olvi"); los guiones tienen unos 24.000 y 25.800. Primero se pensó que era el orden de las secciones y se añadió al final de `olvido.md` y `animas.md` "Después de la escena 1" y "Fin del guion" (subido; se deja, no molesta).
- Cambio (7-12-2026, decisión del usuario): se trabaja con la URL. "Copiar guion" ya no copia el texto del md, sino la frase "Eres el Máster de un juego de rol. Lee entero este guion para conocer las reglas que debes seguir, y síguelo exactamente: <url del md>". Probado en local con las dos historias; sin probar en Android. Ojo: antes, con una URL, Claude solo recibía un resumen; si vuelve a pasar, la alternativa es copiar el guion en dos partes.
- La URL no sirve (7-12-2026, prueba del usuario en Android): Claude recibe un resumen de la página, no el texto; se pierden reglas y lo secreto sale mal o no sale. No volver a proponerlo.
- LÍMITE: la app de Claude en Android corta el texto pegado en 20.000 caracteres. Por eso "Copiar guion" son ahora dos botones, "Copiar parte 1" y "Copiar parte 2" (`splitGuion` en `index.html` parte el md por secciones `##`, cerca de la mitad). Claude responde "Pega la parte 2." tras la primera (Fase 1 de `olvido.md` y `animas.md`). Regla: cada parte, con su frase inicial, debe quedar por debajo de 20.000 caracteres; comprobarlo al crear o ampliar un guion (si un guion pasa de unos 38.000, hacen falta tres partes).
- Partida de prueba 3 (7-12-2026, Dani solo con P3 Andrés Vidal, sin tutorial; victoria en la ronda 3; transcripción en Descargas, `partida-calle-del-olvido-2026-12-07.md`). El guion en dos partes funcionó en Android. Cambios aplicados (orden del usuario: "aplica todo") en `olvido.md`, `animas.md` e `index.html`:
  - Secretos solo personales (decisión del usuario): quedan S1 a S5 y S6 (antes S11: Tomás / Lucía). Los antiguos S6 a S10 (ruidos, trampilla/puerta, pista A, pista B, bar) se narran en voz alta. Quitados de `SEC`, `SEC_ANIMAS`, `TIT` y `TIT_ANIMAS`.
  - Bonus solitario: apartado en la ficha de la web (3 puntos, − y +, tope 3). Con un solo jugador, el Máster lo explica en el tutorial o al empezar sin tutorial; sirve para cualquier habilidad, también una que el investigador no tenga.
  - L4: si nadie tiene Teología, Ocultismo ni Lenguas y preguntan al padre Pablo, él lee los papeles (la pista B nunca queda bloqueada).
  - Psicología sirve como Charla para sacar información; cada pista se aplica a quien dice el guion (Psicología en L1 es sobre Ferrer).
  - Regla "No inventes NADA" (la secretaria que no habla más, el cajón cerrado, el olor a cera); detalle extra sin texto en el guion = "no hay nada más" y no se gasta el punto.
  - La carta de un lugar se da en cuanto se conoce, no cuando dicen que van (L6 con el nombre de Tomás o la factura).
  - El Máster repasa todo lo averiguado cuando el jugador pregunta qué sabe (al usuario le gustó).
  - César atlético, no robusto. El cajón de Ferrer no está cerrado. La carpeta del sello (expediente en Ánimas) se la pueden llevar para enseñar el símbolo en L5.
  - Sin cambiar, a petición del usuario: quemar cuerpo y libro son dos tiradas; las cerillas solas no alumbran.
  - Probado en local (bonus, secretos, partes de 9.909/14.360 y 10.232/16.552 caracteres); sin probar en Android.
- Reparto de habilidades al escoger (7-12-2026, petición del usuario: P3 tenía poca Charla y Medicina no da pistas clave). En la pantalla de escoger investigador se pueden pasar puntos de investigación de una habilidad a otra, también a una que no tenga (salen todas, las que no tiene a 0; lista `INV` e `invPool` en `index.html`). Hay que repartir todos para poder aceptar. La ficha guarda los máximos nuevos (`mx`); "Restablecer ficha" vuelve a ese reparto, no al de la carta.
- Bonus solitario (cambio del usuario): ya no está en la ficha ni se usa durante la partida. Es el botón "Juego solo" de la pantalla de escoger: suma 3 puntos de investigación para repartir.
- Guiones (`olvido.md`, `animas.md`): Fase 2 explica el reparto y "Juego solo". Cambio (7-12-2026, decisión del usuario): el jugador ya no dice sus cambios al empezar. El Máster se basa en las habilidades de la carta y, si un jugador dice que gasta un punto de una habilidad que no está en su carta ("Uso un punto de Documentación"), lo acepta (la añadió al escoger) y da la pista. En la ficha de la web, las habilidades añadidas salen marcadas "(añadida)". Quitado el bonus del tutorial. Partes: 9.688/15.421 y 10.232/16.613 caracteres. Probado en local; sin probar en Android.
- Ilustraciones: el usuario las sigue viendo "terribles" (7-12-2026) y pregunta si se pueden mejorar.
- Prueba en Blender (7-12-2026, orden del usuario): render 3D de L2 (casa de noche, farola, árboles sin hojas, ventanas tapiadas, una figura en la ventana encendida). Ficheros en `ilustraciones/` (`L2_casa_blender.png`, 800×920; escena `L2_casa.blend`). El complemento MCP de Blender del usuario es la 1.8: no genera imágenes con IA (haría falta actualizarlo). El usuario la aprobó: ya está en la web, en la carta L2 de la calle del Olvido (`ilustraciones/L2_casa.jpg`, 42 KB; en `ST.olvido.art.L2` de `index.html`; CSS `.art img`). Las Ánimas sigue con su SVG. Modelos guardados en `L2_casa.blend` (con commit, por petición del usuario). Siguiente idea del usuario: hacer un personaje en Blender.
- Prueba de personaje en Blender (7-12-2026, el usuario escogió P3 Andrés): figura hecha con piezas (abrigo por perfil, sombrero, gafas redondas, bufanda roja, maletín de médico) en una calle de noche con farola, pared y niebla. Ficheros `ilustraciones/P3_andres.jpg` (800×540, 16 KB) y `P3_andres.blend`. Al usuario le pareció demasiado simple y pidió más realismo en Blender ("se que puedes").
- Andrés rehecho (7-12-2026): cuerpo con modificador Skin, cabeza modelada (mandíbula, pómulos, cejas, nariz, orejas, bigote, pelo canoso, gafas redondas de alambre), abrigo cruzado con pliegues, solapas y la mano izquierda en el bolsillo, sombrero de fieltro, bufanda granate, guante y maletín Gladstone de cuero con correas y latón. Escena: farola a contraluz, lluvia, niebla, charcos y desenfoque; render con Cycles por CUDA (OptiX falla en la RTX 3060 del usuario). Al usuario le gustó ("mucho mejor"). `ilustraciones/P3_andres.jpg` (800×540, 30 KB) y `P3_andres.blend`, con commit local. Ya está en la web (orden del usuario): carta de P3 en escoger investigador y en Mi personaje. Las imágenes de investigador van en `IMG` de `index.html` (`IMG[P]` = ruta del JPG); sin entrada, sale el SVG de `ILL`.
- L1 inmobiliaria en Blender (7-12-2026, el usuario escogió L1 entre los lugares): oficina al atardecer con lluvia en la ventana, mesa de Ferrer con carpetas, plano, carpeta con sello de lacre, lámpara verde y café; estantería, archivador, reloj. La mesa de la secretaria con la máquina de escribir está en la escena pero queda fuera del encuadre. `ilustraciones/L1_inmobiliaria.jpg` (800×840, 48 KB) y `L1_inmobiliaria.blend`. Ya en la web (orden del usuario): carta L1 de la calle del Olvido (`ST.olvido.art.L1`). Truco: la luz de ventana va por dentro del cristal e invisible a cámara (si no, la ventana sale blanca).