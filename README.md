# Geometría Sonora

Página web que detecta los dedos de tus manos con la cámara del iPhone y convierte las puntas de los dedos extendidos en **figuras geométricas que suenan**.

- 2 dedos = línea · 3 = triángulo · 4 = cuadrilátero · 5 = pentágono · con dos manos, hasta 10 lados.
- **Nota** = número de lados (Do mayor pentatónica) · **volumen** = área · **octava** = altura en pantalla.
- **Onda**: línea = sine, triángulo = triangle, cuadrilátero = square, pentágono o más = sawtooth con filtro lowpass.
- 🤏 **Pellizco** (pulgar + índice): suelta la figura; queda flotando, rota, rebota y suena al chocar.
- ✊ **Puño durante 1 s**: borra todas las figuras.
- Barra inferior: cambiar cámara, silenciar, borrar todo y tomar foto (PNG con video + figuras).

Todo está en un solo `index.html` (HTML + CSS + JS vanilla), sin backend ni build. Usa:

- [MediaPipe Tasks Vision](https://www.npmjs.com/package/@mediapipe/tasks-vision) `HandLandmarker` (por CDN de jsDelivr, versión fijada `1.4.0`) en modo `VIDEO`, hasta 2 manos.
- Web Audio API (todo el sonido es sintetizado, sin archivos de audio).
- Canvas 2D con `devicePixelRatio` (limitado a 2× para mantener la fluidez con el glow).

> La cámara solo funciona en **HTTPS** (o en `localhost`). Las imágenes se procesan en el teléfono; no se envían a ningún servidor.

---

## Probar en local

`getUserMedia` exige un **contexto seguro**. En la computadora `http://localhost` cuenta como seguro, pero en el iPhone necesitas una URL **HTTPS**.

### Opción A — En la computadora (rápido, con la webcam)

```bash
cd camera
```

```bash
python3 -m http.server 8000
```

Abre `http://localhost:8000` en Chrome o Safari de escritorio.

### Opción B — En el iPhone con un túnel HTTPS (recomendado)

1. Arranca el servidor local (como en la opción A) en el puerto 8000.
2. En otra terminal abre un túnel. Cualquiera de estos sirve:

   **Cloudflare Tunnel** (sin cuenta):

   ```bash
   cloudflared tunnel --url http://localhost:8000
   ```

   **ngrok** (requiere cuenta gratuita):

   ```bash
   ngrok http 8000
   ```

   **localhost.run** (solo SSH, sin instalar nada):

   ```bash
   ssh -R 80:localhost:8000 nokey@localhost.run
   ```

3. Copia la URL `https://…` que te da el túnel y ábrela en **Safari del iPhone**.
4. Toca **Empezar** y acepta el permiso de cámara.

### Opción C: servidor HTTPS en tu red local

Con [mkcert](https://github.com/FiloSottile/mkcert) puedes crear un certificado de confianza para la IP de tu computadora:

```bash
mkcert -install
```

```bash
mkcert 192.168.1.50
```

```bash
npx http-server -S -C 192.168.1.50.pem -K 192.168.1.50-key.pem -p 8443
```

(Cambia `192.168.1.50` por la IP de tu computadora.) Para que el iPhone confíe en el certificado, instala la CA raíz de mkcert en el teléfono (AirDrop del archivo `rootCA.pem` que muestra `mkcert -CAROOT`, luego **Ajustes › General › VPN y gestión de dispositivos** para instalar el perfil, y **Ajustes › General › Información › Ajustes de confianza de certificados** para activarlo). Abre `https://192.168.1.50:8443`. El túnel de la opción B es más sencillo.

---

## Publicar en GitHub Pages (paso a paso)

1. **Sube el proyecto a GitHub.** El repositorio debe tener `index.html` en la raíz (este ya lo tiene):

   ```bash
   git add index.html README.md
   ```

   ```bash
   git commit -m "Geometría Sonora"
   ```

   ```bash
   git push origin main
   ```

2. En GitHub, abre el repositorio → **Settings** → **Pages** (menú de la izquierda).
3. En **Build and deployment → Source** elige **Deploy from a branch**.
4. En **Branch** elige `main` y la carpeta `/ (root)`, y pulsa **Save**.
5. Espera 1–2 minutos. Arriba de esa misma página aparecerá:
   *Your site is live at* `https://<tu-usuario>.github.io/<nombre-del-repo>/`
6. Verifica que **Enforce HTTPS** esté marcado (GitHub Pages lo activa por defecto).
7. Abre esa URL en **Safari del iPhone**, toca **Empezar** y permite la cámara.
   Opcional: **Compartir → Agregar a pantalla de inicio** para abrirla como app.

> **Repositorio privado:** GitHub Pages en repos privados requiere un plan de pago (GitHub Pro/Team/Enterprise). Con un plan gratuito, haz público el repositorio en **Settings → General → Danger Zone → Change visibility**.

Cada `git push` a `main` vuelve a publicar la página automáticamente.

---

## Consejos para el iPhone

- **No se oye nada:** sube el volumen. En iOS 16.4+ la página pide reproducir aunque el interruptor de silencio esté activado (`navigator.audioSession`). En versiones anteriores, quita el modo silencio.
- **Permiso de cámara denegado:** en Safari toca **aA** → **Configuración del sitio web** → **Cámara** → **Permitir**, o ve a **Ajustes › Apps › Safari › Cámara**. Luego toca **Reintentar**.
- **Primera carga lenta:** el modelo (~7.5 MB) y el motor WASM se descargan una vez; después quedan en la caché del navegador. El modelo empieza a descargarse en cuanto se abre la portada.
- **Mejor detección:** buena luz, la mano completa a la vista y a 30–60 cm del teléfono.
- **Foto:** en el iPhone se abre la hoja de compartir; elige **Guardar imagen** para guardarla en Fotos.

## Detalles técnicos

| Aspecto | Implementación |
| --- | --- |
| Dedos extendidos | Índice a meñique: distancia punta–muñeca contra PIP–muñeca. Pulgar: distancia de la punta a la base del dedo medio, normalizada por el tamaño de la palma. Ambos con histéresis. |
| Suavizado | Promedio exponencial adaptativo por landmark: más suave con la mano quieta y más rápido cuando se mueve. Las manos se emparejan entre fotogramas por la posición de la muñeca. |
| Detección | `detectForVideo` a ~30 fps dentro de `requestAnimationFrame`. El dibujo va a la frecuencia de la pantalla. Delegado GPU, con CPU como respaldo. |
| Figura | Las puntas se ordenan por ángulo alrededor del centroide, lo que da un polígono simple. Área con la fórmula del área de Gauss (shoelace). |
| Sonido en vivo | Cuatro osciladores (sine/triangle/square/saw), con crossfade entre ellos para cambiar de onda sin clics. Todos los cambios usan `setTargetAtTime`. Paneo según la posición horizontal. |
| Golpes | `pluck()` con envolvente ADSR y filtro, que suena al rebotar en los bordes y al chocar con otra figura (choque elástico entre círculos envolventes). |
| Salida | Master → compresor → limitador, más una reverb de convolución sintética. |
| Pellizco | Al juntar los dedos se suelta la figura con más vértices de los ~450 ms anteriores, porque al pellizcar la figura ya se deformó. |

Para depurar, `?debug` en la URL expone `window.__gs` (por ejemplo, para inyectar landmarks).
