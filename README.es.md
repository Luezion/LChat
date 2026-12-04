# LChat

[English](README.md) · **Español** · [Português](README.pt-BR.md)

El chat de Twitch encima de tus juegos. Escribe el nombre de un canal (Twitch, YouTube, Kick o TikTok), haz clic en **Conectar** y el chat aparece encima de todo en tu pantalla, incluso de juegos en pantalla completa sin bordes como Valorant. Los clics del ratón pasan directo al juego.

Lee tu chat sin apartar la vista del juego y sin un segundo monitor. App hermana de [LLyrics](https://github.com/Luezion/LLyrics).

![Estilos listos](docs/previa.png)

## Descargar

1. Entra en [**Releases**](https://github.com/Luezion/LChat/releases/latest) y descarga `LChat-windows.zip`.
2. Extrae el zip completo en una carpeta tuya (ej.: `Documentos\LChat`). Evita "Archivos de programa": ahí la app no puede actualizarse sola.
3. Haz doble clic en `LChat.exe`. Si aparece "Windows protegió tu PC", haz clic en **Más información › Ejecutar de todas formas** (la app no tiene firma de pago).
4. Escribe el canal (ej.: `ibai` o `https://twitch.tv/ibai`) y haz clic en **Conectar**.

No hace falta iniciar sesión: la app solo **lee** el chat.

## Qué hace

- **Twitch, YouTube, Kick y TikTok** a la vez, con el ícono de la plataforma junto a cada mensaje (puedes usar tus propias imágenes).
- **5 diseños**: lista clásica, burbujas, desplazamiento lateral (estilo niconico), posición aleatoria y destacado (solo el último mensaje, grande).
- **"Dejar libre el centro de la pantalla"** para shooters: nada pasa por encima de la mira.
- **Emotes** de Twitch, 7TV, BetterTTV y FrankerFaceZ, incluidos los animados.
- **Insignias** de streamer, mod, VIP y sub, y el color del nombre de cada persona.
- **Destacados** para subs, regalos, raids, anuncios y mensajes que mencionan al streamer.
- **Filtros**: ocultar bots, `!comandos`, enlaces y palabras bloqueadas; mostrar solo subs/VIPs/mods.
- Los mensajes borrados por moderadores (y timeouts/bans) **desaparecen de la pantalla al instante**.
- Fuentes, degradados, arcoíris, contorno, brillo, sombra, fondo en franja/burbuja/panel, animaciones de entrada y salida, vista previa en vivo.
- **Mis estilos**: guarda tus estilos y compártelos como un código de texto (`LCH1-…`).
- Se actualiza sola: cuando sale una versión nueva, una ventana te pregunta si quieres actualizar.
- English, Español y Português.

![Desplazamiento lateral y posición aleatoria](docs/layouts.png)

## Mostrar el chat en el directo (OBS)

1. En LChat: **Ajustes › Directo (OBS)** › **Copiar enlace** (esto ya lo activa).
2. En OBS: **Fuentes › + › Navegador**, pega el enlace en **URL** y usa el ancho/alto de tu pantalla (ej.: 1920 × 1080).
3. Clic derecho en la fuente › **Transformar › Ajustar a la pantalla**, y déjala encima del juego. El chat aparece en el mismo lugar que en tu pantalla.

Tus espectadores ven el chat con el mismo estilo que en tu pantalla. Todo funciona en tu PC (`localhost`): sin cuenta, nada va a internet. También puedes dejar el chat **solo en el directo**.

## Atajos (puedes cambiarlos en Ajustes › Atajos)

| Atajo | Qué hace |
|---|---|
| `Ctrl+Alt+C` | mostrar/ocultar el chat |
| `Ctrl+Alt+M` | modo mover: arrastra la caja del chat y cambia su tamaño desde la esquina; vuelve a pulsar para terminar |
| `Ctrl+Alt+S` | ajustes |

Usan Ctrl+Alt para no chocar con los de LLyrics (Ctrl+Shift).

## ¿Es seguro con anticheats?

LChat no lee la memoria del juego, no inyecta nada y no captura la pantalla. Es solo una ventana transparente que queda encima y deja pasar los clics, lo mismo que hacen Discord y OBS. Usa el juego en **pantalla completa sin bordes (ventana)**: en pantalla completa exclusiva ningún overlay puede aparecer encima.

---

Sin relación oficial con Twitch. Fuentes bajo la SIL Open Font License (ver `fonts/`).
