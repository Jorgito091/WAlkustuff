# Calendario de guardias JAC: sedes USE y GWM

Última actualización: 29 de diciembre de 2026

## Lo más importante

En las pantallas de JAC las dos sedes se llaman **USE** y **GWM**. Es solo el nombre que se ve: por dentro se usan los mismos campos de usuario que en BYD Tijuana.

| En JAC se ve | Campos de Walcu que usa | Clave en el código |
|---|---|---|
| **USE** | Zona Río | `zr` / `ZR` |
| **GWM** | Vía Rápida | `vr` / `VR` |

Por eso, al abrir el perfil de un asesor de JAC en Walcu, los campos siguen diciendo "Zona Río" y "Vía Rápida". Es normal.

## Pantallas

| Pantalla | Para qué sirve | ¿Edita? | Abre en |
|---|---|---|---|
| [CalendarioGeneralGerentesJacMenuInteractivo](https://crm.walcu.com/crm/rules/6b33f90b80b3f58736686300) | Colocar las guardias de cada asesor | Sí | USE |
| [CalendarioVistaGerentesJACMenuInteractivo](https://crm.walcu.com/crm/rules/6b33fc1f35f0669a99b6e27a) | Ver las guardias y BTL de todos los asesores | No | Todas |
| [CalendarioGeneralAsesoresJACMenuInteractivo](https://crm.walcu.com/crm/rules/6b33fecd35f0669a99baad57) | Ver las guardias de todos, por sede | No | GWM |
| [CalendarioPersonalJACAsesoresMenuInteractivo](https://crm.walcu.com/crm/rules/6b3400d518932dde98e153de) | Cada asesor ve sus guardias y BTL | No | Todas |

Son copias de las pantallas de BYD Tijuana. Un cambio en las de Tijuana no pasa solo a las de JAC, ni al revés.

## Qué campo usa cada turno

| Turno | USE (Zona Río) | GWM (Vía Rápida) |
|---|---|---|
| Matutina, mes actual | `guardia_matutina_zona_rio` | `guardias_matutinas_via_rapida` |
| Vespertina, mes actual | `guardia_vespertina_zona_rio` | `guardia_verspertina_via_rapida` |
| Intermedia (GIT), mes actual | `g_intermedia_zona_rio` | `g_intermedia_via_rapida` |
| Matutina, mes siguiente | `g_sm_day_zona_rio` | `g_sm_day_via_rapida` |
| Vespertina, mes siguiente | `g_sm_tarde_zona_rio` | `g_sm_tarde_via_rapida` |
| Intermedia, mes siguiente | `guardia_itsm_zr` | `guardia_itsm_vr` |

`guardia_verspertina_via_rapida` está escrito así en Walcu, con la errata. No hay que corregirlo en el código, porque dejaría de encontrar el campo.

## Cómo se guardan

1. El gerente coloca las guardias en la pantalla general y presiona "Enviar Selección".
2. Se manda una petición por cada asesor con cambios. Cada una lleva las dos sedes.
3. La recibe [EndpointCalendarioGeneralMenuInteractivo](https://crm.walcu.com/crm/rules/6b22ebaf9f8223dc191bbf08), que escribe en los campos de la tabla anterior.

Ese endpoint es el mismo que usa Tijuana. Si se modifica, afecta a las dos marcas.

Los datos viajan con las terminaciones `ZR` y `VR`:

| Dato | USE | GWM |
|---|---|---|
| Matutina | `GDZR` | `GDVR` |
| Vespertina | `GNZR` | `GNVR` |
| Intermedia | `GITZR` | `GITVR` |
| Matutina, mes siguiente | `SMGDZR` | `SMGDVR` |
| Vespertina, mes siguiente | `SMGNZR` | `SMGNVR` |
| Intermedia, mes siguiente | `GITSZR` | `GITSVR` |

## Reglas de las pantallas

- **A quién muestran:** a los usuarios con la misma ubicación que quien la abre. JAC Culiacán y JAC Mochis se ven por separado. La pantalla personal muestra solo a quien la abre.
- **Mes siguiente:** solo se ven y se colocan los primeros 5 días.
- **Guardias repetidas:** en la pantalla general de gerentes, un asesor no puede tener el mismo turno del mismo día en USE y en GWM.
- **Intermedia:** en la general de gerentes solo se coloca en sábado y domingo.
- **Límite de guardias:** la general de gerentes no deja enviar más guardias que las "recomendadas". Ese número sale hoy de los campos de **porcentaje de cierre**, no de una cantidad de guardias (ver pendientes).

## Cómo cambiar los nombres

El texto está en la acción que muestra la pantalla (`displayIframe`), dentro del HTML:

| Pantalla | Qué cambiar |
|---|---|
| General gerentes | `label` en `ZONES`, los dos botones `zone-btn`, la etiqueta `zoneChip` y el aviso "Deja cada guardia solo en…" |
| General asesores | `label` en `ZONES` y los dos botones `zone-btn` |
| Vista gerentes y Personal asesores | `name` y `code` en `SITES`, y los botones de `siteFilter` |

**No se deben cambiar** `zr`, `vr`, `ZR`, `VR` ni los nombres de los campos: con ellos se leen y se guardan las guardias.

Si algún día se invierten USE y GWM, las guardias ya guardadas no se mueven de campo: aparecerían con el otro nombre.

## Pendientes

- [ ] Publicar CalendarioPersonalJACAsesores, si no se ha hecho. Las otras tres ya se comprobaron publicadas el 29 de diciembre de 2026.
- [ ] Revisar el límite de guardias. Como usa el porcentaje de cierre, un asesor con 18 % puede tener hasta 18 guardias por sede, y uno con 0 % no podría recibir ninguna.
- [ ] Confirmar que el menú interactivo abra estas pantallas para los usuarios de JAC.
- [ ] Probar en Walcu con un usuario de JAC. Hasta ahora se probaron en local con asesores inventados.