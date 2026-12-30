# Menú interactivo: cómo funciona cada menú

Última actualización: 30 de diciembre de 2026

## Lo más importante

- Todo empieza en una sola regla de Walcu: [MenuInteractivo](https://crm.walcu.com/crm/rules/6af20983069421a12baa8aef).
- Esa regla elige **uno de 6 menús** según el rol y la ubicación del usuario.
- Cada botón del menú llama a un endpoint de Walcu. El endpoint abre la pantalla (calendario, BTL, etc.) y le responde al menú con el código `418`, que es la señal para cerrarse.
- Las pantallas que editan mandan lo capturado a otro endpoint, que escribe en los campos del usuario.
- Todo el código de este flujo, tal como estaba publicado en Walcu el 30 de diciembre de 2026, está en esta carpeta.

## Qué hay en la carpeta

Una carpeta por tipo de menú. Cada una tiene el menú y las pantallas que abren sus botones:

```
MenuInteractivo/
├── GuiaMenuInteractivo.md      esta guía
├── General/                    todas las agencias, salvo BYD Tijuana y JAC Culiacán
├── Tijuana/                    BYD Tijuana (Zona Río y Vía Rápida)
├── JAC/                        JAC Culiacán (USE y GVM) + GuiaJAC.md
└── Compartido/                 BTL y Seguimiento correcto, iguales para los 3 menús de gerentes
```

`General/`, `Tijuana/` y `JAC/` tienen los mismos 6 archivos:

| Archivo | Qué es | Quién lo ve |
|---|---|---|
| `MenuGerentes.html` | Menú | Gerentes |
| `GerentesCalendarioEdicion.html` | Colocar las guardias de los asesores | Gerentes |
| `GerentesCalendarioVista.html` | Ver las guardias de todos (solo lectura) | Gerentes |
| `MenuAsesores.html` | Menú | Asesores |
| `AsesoresCalendarioGeneral.html` | Ver las guardias de todos (solo lectura) | Asesores |
| `AsesoresCalendarioPersonal.html` | Ver sus propias guardias y BTL | Asesores |

Cada carpeta tiene además `capturas/`, con una imagen de cada archivo (mismo nombre, `.png`). Se tomaron el 30 de diciembre de 2026 con **asesores inventados** (Ana López, Carlos Ruiz…), porque fuera de Walcu las pantallas no reciben datos reales. Sirven para ver cómo se ve cada pantalla, no qué guardias hay.

En Walcu cada archivo es el HTML del `displayIframe` de una regla. Qué regla corresponde a cada uno está en las tablas de "Los menús y sus pantallas".

Los endpoints que solo guardan datos (no muestran pantalla) no tienen archivo: lo que reciben y en qué campos escriben está explicado en esta guía.

Los archivos son una copia de lo publicado en Walcu el 30 de diciembre de 2026. Si se cambia algo en Walcu, hay que copiarlo aquí también.

## Cómo se abre el menú

1. El usuario cambia su estado en Walcu al estado del menú interactivo (`current_state = 6af204577abdb09f946a3368`).
2. Ese cambio dispara la regla **MenuInteractivo** (disparador `path_change` sobre `/current_state`).
3. Un `switch` revisa al usuario de arriba hacia abajo y usa **la primera rama que coincide**.
4. La rama muestra su menú en pantalla completa (`displayIframe`, espera máxima de 12 horas).

## Qué menú ve cada usuario

| Rol | ID en Walcu |
|---|---|
| Gerente (dos roles) | `68d1882efb5384fe8cf01d01`, `68d186a1a4b85526e9fe55eb` |
| Asesor | `68d18308674a23c07c3eeb77` |

| # | Rama | Condición | Menú |
|---|---|---|---|
| 0 | gerentes | Rol gerente y ubicación distinta de "byd tijuana" | `General/MenuGerentes.html` |
| 1 | asesores | Rol asesor y ubicación distinta de "byd tijuana" | `General/MenuAsesores.html` |
| 2 | BYD TIJUANA gerentes | Rol gerente y ubicación "byd tijuana" | `Tijuana/MenuGerentes.html` |
| 3 | byd tijuana asesores | Rol asesor y ubicación "byd tijuana" | `Tijuana/MenuAsesores.html` |
| 4 | Jac culiacan gerentes | Rol gerente y ubicación "jac culiacán", **o** `_id !=` dos IDs de prueba | `JAC/MenuGerentes.html` |
| 5 | jac asesores | Rol asesor y ubicación "jac culiacán", o uno de los dos IDs de prueba | `JAC/MenuAsesores.html` |
| 6 | (si no) | Nadie de lo anterior | No muestra nada |

Los menús de JAC son solo para **JAC Culiacán**. JAC Mochis y las demás agencias usan los menús generales (ramas 0 y 1).

### Problema: JAC Culiacán no llega a sus menús

Las ramas 0 y 1 solo excluyen "byd tijuana", y se revisan antes que las de JAC:

- Un **gerente de JAC Culiacán** cumple la rama 0 y ve el menú **Gerentes general**.
- Un **asesor de JAC Culiacán** cumple la rama 1 y ve el menú **Asesores general**.
- La rama 4 tiene `OR _id != 6a3c0cc2ce067ddca9cbd916,67f8442f218d0b281eec3e76`. Deja entrar a casi cualquiera que no haya entrado antes. Parece una condición de prueba que se quedó.

Hay dos formas de arreglarlo:

- Agregar `AND location != "jac culiacán"` a las ramas 0 y 1.
- O mover las ramas 4 y 5 arriba de las ramas 0 y 1.

En los dos casos hay que quitar el `OR _id != …` de la rama 4. No se cambió nada en Walcu.

## Cómo funciona un menú por dentro

Los 6 menús funcionan igual:

1. Walcu reemplaza `{{1.user._id}}` por el ID del usuario (`const USER_ID`).
2. La lista `OPTIONS` define los botones: `label` (texto), `hint` (descripción), `icon` y `endpoint` (URL que llama).
3. Al presionar un botón se hace un `POST` al `endpoint` con `{ "id": USER_ID }`.
4. Mientras espera, muestra una animación de carga (Three.js desde un CDN).

| Respuesta | Qué hace el menú |
|---|---|
| `418` | Se cierra (`walcu.cancel()`). La pantalla pedida ya se abrió. |
| Otro código | "El servidor respondió con el código …" |
| Más de 1 minuto | "La solicitud tardó más de 1 minuto". No aplica a las opciones con `noTimeout: true`. |
| Error de red | "No se pudo conectar con el servidor" |
| Opción sin `endpoint` | Solo en gerentes Tijuana y JAC: "está caído por el momento", sin llamar a nada. |

Todos los endpoints empiezan con `https://portal.crm.walcu.com/endpoints/famous-rising-victory/`. Abajo solo va la parte final. El final sale del nombre de la regla en minúsculas: "ENDP CalendarioGuardias 2.0" → `endp-calendarioguardias-20`.

## Cómo funciona una pantalla por dentro

Cada pantalla es una regla de tipo **endpoint** con estos pasos:

1. Recibe el `POST` del menú con `{ "id": … }`.
2. **Búsqueda 1:** el usuario que abrió el menú (`_id = {{1.request.body.id}}`).
3. **Búsqueda 2:** los usuarios que hay que mostrar, casi siempre los de su misma ubicación. Junta sus campos en un texto con forma de JSON (`reduce`).
4. Responde `418` al menú.
5. Abre la pantalla (`displayIframe`). El texto de la búsqueda 2 llega dentro del HTML como `{{<búsqueda>.text.value}}` en un `<script type="text/plain">`.

Las pantallas leen ese texto de forma tolerante: aceptan objetos pegados, comas sobrantes y comillas escapadas. Si no pueden leerlo, lo dicen en el panel izquierdo.

Las pantallas personales y las vistas de gerentes también buscan un usuario de la ubicación con `nombtl` lleno. De ahí sacan los nombres de las 5 zonas BTL (`{{su7oo.user.nombtl}}`).

## Los menús y sus pantallas

### Gerentes general — `General/`

Para gerentes de cualquier ubicación salvo BYD Tijuana (incluye JAC Mochis).

| Botón | Endpoint | Regla | Archivo | ¿Edita? |
|---|---|---|---|---|
| Calendario edicion | `calendariomenuprueba` | [CalendarioMENUPrueba](https://crm.walcu.com/crm/rules/6af20523c1a46af3ee7dfcc7) | `General/GerentesCalendarioEdicion.html` | Sí, vía `endp-calendarioguardias-20` |
| Calendario vista | `calendariogeneralmenu` | [CalendarioGeneralMenu](https://crm.walcu.com/crm/rules/6b106f4d322b49ef2cfc39f6) | `General/GerentesCalendarioVista.html` | No |
| BTL edicion | `calendariobtl` | [CalendarioBTL](https://crm.walcu.com/crm/rules/6af778a8395038d29edc8d59) | `Compartido/BTLEdicion.html` | Sí, vía `btl` |
| BTL vista | `btlgeneral` | [BTLGeneral](https://crm.walcu.com/crm/rules/6aff3e78c212ac707f22921e) | `Compartido/BTLVista.html` | No |
| Seguimiento correcto | `menusc-prueba` | [MenuSC Prueba](https://crm.walcu.com/crm/rules/6af498e5c4bab8ee6daf3f90) | `Compartido/SeguimientoCorrecto.html` | Sí, vía los endpoints de SeguimientoCorrecto |

- Usa los campos de guardia **de una sola sede**: `guardia_matutina`, `guardia_vespertina`, `guardia_intermedia`, `g_sm_day`, `g_sm_tarde` y `guardia_itsm`.
- **Calendario edicion** muestra también `cantidad_de_guardias` de cada asesor (`GE`).
- Las guardias se guardan en [ENDP CalendarioGuardias 2.0](https://crm.walcu.com/crm/rules/6ae397d8db7407531bf162e8). Ese endpoint primero vacía los 6 campos y después escribe lo recibido (`GD`, `GN`, `GIT`, `SMGD`, `SMGN`, `GITS`).

### Asesores general — `General/`

| Botón | Endpoint | Regla | Archivo | Qué muestra |
|---|---|---|---|---|
| Calendario general | `calendariogeneralasesoresmenuinteractivo` (sin límite de 1 min) | [CalendarioGeneralAsesoresMenuInteractivo](https://crm.walcu.com/crm/rules/6b1980c6c60ee54841c77a53) | `General/AsesoresCalendarioGeneral.html` | Guardias de todos los asesores activos de su ubicación. Solo lectura. |
| Calendario personal | `calendariopersonalasesoresmenuinteractivo` | [CalendarioPersonalAsesoresMenuInteractivo](https://crm.walcu.com/crm/rules/6b1981653235623a0d80f1a7) | `General/AsesoresCalendarioPersonal.html` | Sus propias guardias y BTL. Solo lectura. |

La pantalla personal de este menú no muestra el mes siguiente: no trae `SMGD`, `SMGN` ni `GITS`, a diferencia de las de Tijuana y JAC.

### Gerentes Tijuana — `Tijuana/`

Usa dos sedes, **Zona Río** (`zr`) y **Vía Rápida** (`vr`).

| Botón | Endpoint | Regla | Archivo | ¿Edita? |
|---|---|---|---|---|
| Calendario edicion | `calendariogeneralgerentestijuanamenuinteractivo` | [CalendarioGeneralGerentesTijuanaMenuInteractivo](https://crm.walcu.com/crm/rules/6b22dff71cdb6d277af19cc7) | `Tijuana/GerentesCalendarioEdicion.html` | Sí, vía `endpointcalendariogeneralmenuinteractivo` |
| Calendario vista | `calendariovistagerentestijuanamenuinteractivo` | [CalendarioVistaGerentesTijuanaMenuInteractivo](https://crm.walcu.com/crm/rules/6b2d4141f377cdcb43a289f8) | `Tijuana/GerentesCalendarioVista.html` | No |
| BTL edicion / BTL vista / Seguimiento correcto | Los mismos que Gerentes general | | `Compartido/` | |

- **Calendario edicion** recibe, por asesor, las guardias de las dos sedes y su `porcentaje_de_cierre` general y por sede.
- Al enviar, manda una petición por asesor a [EndpointCalendarioGeneralMenuInteractivo](https://crm.walcu.com/crm/rules/6b22ebaf9f8223dc191bbf08) con `GDZR`, `GDVR`, `GNZR`, `GNVR`, `GITZR`, `GITVR`, `SMGDZR`, `SMGDVR`, `SMGNZR`, `SMGNVR`, `GITSZR` y `GITSVR`. Ese endpoint escribe los 12 campos de Zona Río y Vía Rápida. La tabla de campos está en `JAC/GuiaJAC.md`.
- **Calendario vista** junta cada turno de las dos sedes en un solo texto, como `"3,8_12"`: primero Zona Río y después Vía Rápida. La pantalla los separa con `CONFIG.ORDEN_SEDES = ["zr", "vr"]`.

### Asesores Tijuana — `Tijuana/`

| Botón | Endpoint | Regla | Archivo |
|---|---|---|---|
| Calendario general | `calendariogeneralasesorestijuanamenuinteractivo` (sin límite) | [CalendarioGeneralAsesoresTijuanaMenuInteractivo](https://crm.walcu.com/crm/rules/6b21674c06dcd37fdac67ef5) | `Tijuana/AsesoresCalendarioGeneral.html` |
| Calendario personal | `calendariopersonaltijuanaasesoresmenuinteractivo` | [CalendarioPersonalTijuanaAsesoresMenuInteractivo](https://crm.walcu.com/crm/rules/6b202c32044a5dd885e4a114) | `Tijuana/AsesoresCalendarioPersonal.html` |

- Las dos son de solo lectura y muestran las dos sedes.
- La pantalla personal junta las sedes al revés que la vista de gerentes: **primero Vía Rápida y después Zona Río** (`"VR_ZR"`). La pantalla lo lee en ese orden, así que está bien. Si se cambia el orden en la búsqueda, también hay que cambiarlo en el HTML.
- [CalendarioPersonalAsesoresTijuanaMenuInteractivo](https://crm.walcu.com/crm/rules/6b22c901a475aa770e355933) (con "Asesores" antes de "Tijuana") no la usa ningún menú. Solo tiene el disparador y una respuesta sin código; parece una versión vieja que se dejó.

### Gerentes JAC — `JAC/`

Solo para JAC Culiacán. Funciona igual que Gerentes Tijuana: usa los mismos campos y el mismo endpoint para guardar, y BTL y Seguimiento correcto son compartidos. Las sedes se muestran como **USE** (Zona Río) y **GVM** (Vía Rápida).

| Botón | Endpoint | Regla | Archivo |
|---|---|---|---|
| Calendario edicion | `calendariogeneralgerentesjacmenuinteractivo` | [CalendarioGeneralGerentesJacMenuInteractivo](https://crm.walcu.com/crm/rules/6b33f90b80b3f58736686300) | `JAC/GerentesCalendarioEdicion.html` |
| Calendario vista | `calendariovistagerentesjacmenuinteractivo` | [CalendarioVistaGerentesJACMenuInteractivo](https://crm.walcu.com/crm/rules/6b33fc1f35f0669a99b6e27a) | `JAC/GerentesCalendarioVista.html` |

### Asesores JAC — `JAC/`

Solo para JAC Culiacán. Funciona igual que Asesores Tijuana, con los nombres USE y GVM.

| Botón | Endpoint | Regla | Archivo |
|---|---|---|---|
| Calendario general | `calendariogeneralasesoresjacmenuinteractivo` (sin límite) | [CalendarioGeneralAsesoresJACMenuInteractivo](https://crm.walcu.com/crm/rules/6b33fecd35f0669a99baad57) | `JAC/AsesoresCalendarioGeneral.html` |
| Calendario personal | `calendariopersonaljacasesoresmenuinteractivo` | [CalendarioPersonalJACAsesoresMenuInteractivo](https://crm.walcu.com/crm/rules/6b3400d518932dde98e153de) | `JAC/AsesoresCalendarioPersonal.html` |

## BTL

| Pantalla | Qué hace |
|---|---|
| **BTL edicion** (`Compartido/BTLEdicion.html`, regla CalendarioBTL) | Muestra a los usuarios de la ubicación con sus guardias y sus 5 zonas BTL. Al enviar, llama a [BTL](https://crm.walcu.com/crm/rules/6afcdb02f73324ad168b9269) (`btl`). |
| **BTL vista** (`Compartido/BTLVista.html`, regla BTLGeneral) | Solo lectura. |
| **BTL** (endpoint) | Recibe `BTL1`…`BTL5` (turno de día) y `BTL1V`…`BTL5V` (turno vespertino), y escribe `guardiabtl1`, `guardiabtl_2`, `guardiabtl_3`, `guardiabtl4`, `guardiasbtl5`, `guardiabtl1v`, `guardiabtl2v`, `guardiabtl3v`, `guardia_btl4v` y `guardiabtl5v`. |

Los nombres de los campos no siguen un mismo patrón (`guardiabtl_2`, `guardiasbtl5`, `guardia_btl4v`). Así están en Walcu, y hay que escribirlos igual.

En la búsqueda de CalendarioBTL, la clave de BTL4 está mal escrita: `""BTL4:"…"` en lugar de `"BTL4":"…"`. La pantalla lo corrige al leer los datos. Si se corrige en Walcu, también funciona.

Los nombres de las zonas salen del campo `nombtl`, separados por coma (por ejemplo "Norte,Centro,Sur,Occidente,Oriente").

## Seguimiento correcto

[MenuSC Prueba](https://crm.walcu.com/crm/rules/6af498e5c4bab8ee6daf3f90) abre la pantalla `Compartido/SeguimientoCorrecto.html`, "Centros y Agencias", que trabaja con estos endpoints:

- `seguimientocorrecto-get`
- `seguimientocorrecto-byd-tijuana-zr`
- `seguimientocorrecto-byd-tijuana-vr`

Esos endpoints son de la carpeta `SeguimientoCorrecto` y no se bajaron aquí.

## Cómo hacer cambios

| Quiero… | Dónde |
|---|---|
| Cambiar el texto o el orden de un botón | `OPTIONS` en el `Menu*.html` de su carpeta |
| Apagar un botón (gerentes Tijuana y JAC) | Dejar su `endpoint` vacío (`''`) |
| Que un botón espere más de 1 minuto | Agregar `noTimeout: true` a la opción |
| Cambiar quién ve qué menú | Condiciones del `switch` en la regla MenuInteractivo |
| Cambiar qué datos ve una pantalla | El `reduce_map` de su segunda búsqueda (en la regla de Walcu) y el HTML que lo lee |
| Publicar un cambio | Pegar el HTML en el `displayIframe` de la regla y publicarla |

- No se debe quitar `{{1.user._id}}` de los menús ni los `{{…text.value}}` de las pantallas: con ellos saben quién las abrió y qué mostrar.
- EndpointCalendarioGeneralMenuInteractivo lo usan Tijuana y JAC. Un cambio ahí afecta a los dos.
- `calendariobtl`, `btlgeneral` y `menusc-prueba` los usan los tres menús de gerentes.

## Pendientes

- [ ] Arreglar las ramas para que JAC Culiacán vea sus menús (ver "Problema").
- [ ] Decidir si se borra CalendarioPersonalAsesoresTijuanaMenuInteractivo, que no se usa.
- [ ] Los endpoints del menú general todavía tienen "Prueba" en el nombre (`calendariomenuprueba`, `menusc-prueba`). Si se renombran, cambia la URL y hay que actualizar los menús.
