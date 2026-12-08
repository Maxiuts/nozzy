# Nozzy

**El almacén de filamento de tu Home Assistant: inventario y registro de cada gramo que gastas.**

Nozzy junta tres proyectos abiertos para que sepas qué filamentos tienes, cuánto le queda a cada bobina y cuánto gastó cada impresión de tus impresoras Bambu Lab. Además, deja identificar y registrar bobinas con una etiqueta NFC pegada al soporte del carrete.

> Estado: proyecto personal en construcción. Todo lo que dice "verificado" se probó en una instalación real (ver más abajo). Lo demás está marcado como pendiente.

## Cómo funciona

```
Impresora Bambu (A1, P2S…)
        │  LAN
        ├──────────────► ha-bambulab ──► Home Assistant  (estado en vivo)
        │
        └──────────────► Bambuddy ───► Spoolman           (inventario + gramos por impresión)
                                              ▲
Tag NFC ──► app de Home Assistant ──► Nozzy ──┘            (identificar / ligar bobinas)
```

- **[Spoolman](https://github.com/Donkie/Spoolman)** es la base de datos: filamentos, bobinas, peso restante y el historial de uso.
- **[Bambuddy](https://github.com/maziggy/bambuddy)** se conecta a la impresora y le dice a Spoolman cuánto filamento gastó cada impresión.
- **[ha-bambulab](https://github.com/greghesp/ha-bambulab)** trae el estado de la impresora a Home Assistant.
- **Nozzy** es lo que va en medio: configuración de Home Assistant (`homeassistant/`) y una guía de instalación (`docs/`) para que todo hable entre sí, más el flujo de tags NFC.

Nozzy no incluye el código de esos proyectos: se instalan aparte y aquí solo se enlazan.

## Qué hace hoy

Verificado en una instalación real:

- Spoolman y Bambuddy corriendo como apps de Home Assistant OS, conectados entre sí.
- La impresora conectada en modo LAN a ha-bambulab y a Bambuddy.
- **Tag NFC → bobina:** al escanear un tag ligado, el teléfono abre la ficha de esa bobina en Spoolman.
- **Tag nuevo:** te avisa, te lleva a Spoolman para crear la bobina y al volver a escanear el mismo tag se liga solo a la bobina recién creada.

Pendiente de verificar:

- Que el gasto de cada impresión se descuente correctamente de la bobina vinculada, en bobinas que no son originales de Bambu (con el AMS Lite).
- Impresoras distintas a la A1 (la P2S es la siguiente en la lista).
- Android (lo probado fue con iPhone).

## Limitaciones conocidas

- **Modo desarrollador:** sin él, Bambuddy solo *lee* la impresora (estado y consumo). No puede mandarle comandos ni escribirle el filamento al AMS. Activarlo exige poner la impresora en modo solo LAN, que la desconecta de la nube de Bambu. Nozzy está pensado para funcionar sin eso.
- **AMS Lite:** estima el restante en porcentaje y no lee bobinas de terceros. Por eso la guía recomienda dejar el peso en manos de Spoolman y no sincronizarlo desde el AMS.
- **Lectura de tags desde el navegador:** Spoolman puede leer tags con el teléfono solo en Android y con HTTPS. Nozzy usa la app de Home Assistant, que sirve también en iPhone.

## Otras impresoras (Creality y otras con Klipper)

Bambuddy solo habla con impresoras Bambu Lab, así que el seguimiento automático de impresiones es distinto para otras marcas. Spoolman sirve igual como inventario compartido, y para descontar el gasto de impresoras con Klipper se usa la integración de Moonraker con Spoolman (no es parte de Nozzy, y aquí **no está probada**):

- Funciona solo en impresoras que corran Klipper con Moonraker. En Creality depende del modelo: hay reportes de que sirve en algunos K1/K1C y en el K2 (con un proyecto de la comunidad), y de que **no** sirve en la Creality Hi por traer un Moonraker sin el módulo de Spoolman.
- Hay que indicar en cada impresora cuál es la bobina activa.
- Si la impresora no puede alcanzar tu Spoolman por red, el peso se ajusta a mano desde Spoolman.

## Varias personas con un solo Spoolman

Un mismo Spoolman puede llevar el inventario de varios amigos:

- Usa el campo **Ubicación** con el dueño por delante: `Ana · Estante`, `Luis · Caja`. Se puede filtrar por ubicación en la biblioteca.
- Spoolman **no tiene usuarios ni permisos**: quien entra puede ver, editar y borrar todo. Úsalo solo con gente de confianza.
- Si quien lo comparte lo corre en su red de casa, que los demás entren por una VPN como Tailscale. No abras puertos de tu router: la API de Spoolman no tiene autenticación.
- No le des a nadie una cuenta de tu Home Assistant solo para usar el inventario: Spoolman se usa directo desde el navegador.

## Requisitos

- Home Assistant OS (probado en una Raspberry Pi 5).
- Una impresora Bambu Lab accesible por LAN.
- Spoolman 0.27 o más nuevo (trae soporte nativo de tags).
- Tags NFC tipo NTAG (213, 215 o 216) y un teléfono con NFC y la app de Home Assistant.

## Instalación

Sigue la guía en [`docs/instalacion.md`](docs/instalacion.md). Los archivos de este repo que se usan en Home Assistant:

| Archivo | Para qué sirve |
|---|---|
| [`homeassistant/nozzy.yaml`](homeassistant/nozzy.yaml) | Comandos REST que hablan con Spoolman |
| [`homeassistant/tag_scan_automation.yaml`](homeassistant/tag_scan_automation.yaml) | Automatización que reacciona al escanear un tag |

## Siguientes pasos

- Soporte reutilizable de carrete con espacio para el tag (`hardware/`).
- Tarjeta de Lovelace con el inventario.
- Alertas de poco filamento.
- Revisar antes de imprimir si la bobina alcanza.

## Licencia

[MIT](LICENSE)
