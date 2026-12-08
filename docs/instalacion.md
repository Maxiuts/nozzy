# Instalación

Guía en el orden en que se armó Nozzy. Probado con Home Assistant OS en una Raspberry Pi 5, una Bambu Lab A1 con AMS Lite, Spoolman 0.27.1, Bambuddy 1.3 y un iPhone. Los nombres de los menús pueden variar un poco según tu versión de Home Assistant.

Antes de empezar, haz un **respaldo** de Home Assistant (Ajustes → Sistema → Copias de seguridad).

## 1. Spoolman

1. En Ajustes → Aplicaciones → Tienda de aplicaciones → ⋮ → Repositorios, agrega `https://github.com/bytenoodle/hassioaddon`.
2. Instala **Spoolman**, actívalo, marca **Iniciar en el arranque** y **Vigilancia** (watchdog).
3. Abre `http://IP-DE-TU-HA:7912`. Esa es la interfaz de Spoolman.

## 2. Impresora en Home Assistant (opcional pero útil)

Instala la integración [ha-bambulab](https://github.com/greghesp/ha-bambulab) desde el Marketplace o HACS y conéctala por **LAN** con la IP, el número de serie y el código de acceso de la impresora (se ven en su pantalla, en el menú de red / modo solo LAN).

- Aparecerá un aviso de "MQTT Encryption Enabled". No es un error de instalación: en ese modo la integración es de solo lectura (menos la luz). Se puede ignorar.
- Para que la impresora no cambie de IP, reserva su IP en el router.

## 3. Bambuddy

1. En Repositorios agrega `https://github.com/Spegeli/homeassistant-app-bambuddy` e instala la app de Bambuddy. Actívala con **Vigilancia** e **Iniciar en el arranque**.
   - Si usas Mosquitto en la misma máquina, revisa el puerto 8883: la impresora virtual de Bambuddy también lo usa.
2. Abre `http://IP-DE-TU-HA:8000`. En la primera pantalla recomiendo **activar la autenticación**: Bambuddy guarda el código de acceso de tu impresora.
3. Añade la impresora con su IP, número de serie y código de acceso. Verás un aviso naranja de "modo desarrollador LAN no activado": no hace falta activarlo para este uso (ver *Limitaciones* en el README). Un error rojo de "comando rechazado" tras vincular una bobina es la misma causa y no afecta el registro de consumo.

## 4. Conectar Bambuddy con Spoolman

1. En Bambuddy → Ajustes → **Filamento**, en "Seguimiento del filamento" elige **Spoolman** (en vez del inventario integrado).
2. URL: `http://IP-DE-TU-HA:7912`, modo de sincronización **Automática**. Debe aparecer *Conectado*.
3. Activa **"Desactivar la sincronización del peso estimado del AMS"** y **no** pulses "Sincronizar pesos de Spoolman desde el AMS". El AMS Lite estima porcentajes poco fiables y pisarían el peso real.
4. Crea tus bobinas en Spoolman (**Add spools**). Una bobina es un carrete físico: crea el filamento una vez (marca, material, color) y todas las bobinas de ese filamento debajo. Usa el campo **Ubicación** para distinguirlas.
5. En la tarjeta de la impresora en Bambuddy, pasa el cursor sobre cada ranura del AMS y pulsa **Vincular a Spoolman**. Esa bobina es la que se descuenta en cada impresión.

## 5. Tags NFC

Necesitas tags NTAG (213/215/216) y la app de Home Assistant en el teléfono.

1. En Home Assistant abre la página de tags (`http://IP-DE-TU-HA:8123/config/tags`, o la entrada **Tags** de Configuración) y pulsa **Añadir etiqueta**. Ponle un nombre (ej. "Soporte 1").
2. Desde el teléfono, abre esa etiqueta en la app y usa la opción de **escribir en la etiqueta NFC**. Acerca el tag a la parte superior del teléfono. En iPhone la app escribe un ID propio en el tag; el UID de fábrica no se usa.
3. Escanéalo una vez para comprobar que aparece "último escaneado" en Home Assistant.
4. Copia `homeassistant/nozzy.yaml` a `/config`, cambia `IP-DE-TU-SPOOLMAN` y agrégalo en `configuration.yaml`:

   ```yaml
   homeassistant:
     packages:
       nozzy: !include nozzy.yaml
   ```

   Comprueba la configuración (Herramientas → YAML) y reinicia Home Assistant.
5. Crea la automatización pegando `homeassistant/tag_scan_automation.yaml` (Automatizaciones → Crear → ⋮ → Editar en YAML), cambiando la IP y tu servicio `notify.mobile_app_…`.
6. Prueba: escanea un tag **sin ligar**. Te llega "Etiqueta nueva". Crea la bobina en Spoolman, vuelve a escanear el tag y se liga a la bobina recién creada. Desde entonces, escanearlo abre su ficha.

Tips:
- **Un tag liga a una sola bobina.** Cuando se acabe un carrete, archívalo y suelta su tag (en la bobina, sección Tags → *Unlink*) para reutilizar el soporte.
- Si ligas por error, desde la ficha de la bobina puedes soltar el tag y volver a empezar.
- No expongas Spoolman a internet: su API no tiene autenticación.

## 6. Compartirlo con otras personas (opcional)

- Crea las bobinas de cada persona con su nombre en la **Ubicación** (`Ana · Estante`). Spoolman no separa usuarios, así que es una convención entre ustedes.
- Quien no esté en tu red entra por Tailscale: instala Tailscale en el equipo donde corre Spoolman y comparte ese equipo con tus amigos. No abras puertos en el router.
- Bambuddy sí tiene usuarios con contraseña, pero solo sirve para impresoras Bambu Lab. Para otras marcas ver la sección de Creality/Klipper del README.

## 7. Comprobar que todo funciona

1. Escanear un tag ligado abre la bobina correcta.
2. Haz una impresión corta con una bobina vinculada y revisa en Spoolman que su peso restante bajó.
3. Si el peso no baja, revisa en Bambuddy que la ranura esté vinculada y que Spoolman aparezca como conectado.
