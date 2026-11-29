# RideMotoHub IA

Publica en ridemotohub.com/blog sin revisión humana: un artículo al día a las 6:30 (Guatemala).
Es una copia adaptada de `scripts/blog-ia` de neuralcodelab, con los mismos controles.

## Qué hace

1. Lee feeds de motos (Motorpasión Moto, RideApart, Asphalt & Rubber y búsquedas de Bing) de las últimas 72 h.
2. Claude (`claude -p`, sin herramientas) elige hasta 5 temas. Sin nota roja: nada de accidentes, crímenes ni robos.
3. Baja al menos 2 fuentes de medios distintos, una de ellas reconocida (`CONFIABLES`) y de menos de 7 días.
4. Redacta en español de Guatemala, con 1 o 2 enlaces a artículos del sitio (para que la gente siga leyendo).
5. Controles fijos (`validar`) y verificador Opus contra las fuentes (`auditar`). Si falla, corrige hasta 2 veces; si no pasa, no publica.
6. Imagen con Cloudflare Workers AI (login de wrangler) en `src/assets/blog-ia/`.
7. Compila el sitio (`npm run build`); si no compila, no publica.
8. Commit y push a `main` (Cloudflare despliega solo), confirma que está en vivo y avisa por Telegram.

El artículo lleva `aiGenerated: true`, autor «Redacción RideMotoHub», preguntas frecuentes y la lista de fuentes.

## Instalación

- Clon propio: `~/.local/share/moto-ia/ridemotohub` (con `npm install`). La corrida real lo resetea a `origin/main`: no trabajes ahí.
- Unidades: copiar `moto-ia.service` y `moto-ia.timer` a `~/.config/systemd/user/` y `systemctl --user enable --now moto-ia.timer`.
- Historial de URLs usadas: `~/.local/state/moto-ia/historial.json`.

## Operación

- Probar sin publicar: `MOTO_IA_SIN_AVISOS=1 python3 -B scripts/moto-ia/publicar.py --prueba /tmp/moto-ia-prueba`
- Pausar: `systemctl --user disable --now moto-ia.timer`
- Correr ya: `systemctl --user start moto-ia.service`
- Logs: `journalctl --user -u moto-ia -n 60`
- Quitar un artículo: borrar su `.md` (y su imagen) y hacer push.
