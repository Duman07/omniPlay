# OmniPlay

App personal de música. Monorepo con dos módulos:

```
omniplay/
├── netlify-backend/          # Paso 1 (listo): micro-backend JSON en Netlify Functions
│   ├── netlify.toml
│   ├── package.json
│   ├── tsconfig.json
│   ├── config/remote-config.json   # edítalo y haz git push para cambiar la config de la app
│   ├── public/index.html
│   ├── netlify/functions/
│   │   ├── config.ts         # GET /api/config
│   │   ├── lyrics.ts         # GET /api/lyrics
│   │   └── fallback.ts       # GET /api/fallback
│   └── src/lib/              # código compartido (http, audius, match, remoteConfig)
└── mobile-app/               # Paso 2 (listo): React Native + Expo, Android e iOS (ver su README)
```

## Desplegar el backend en Netlify

1. Sube este repositorio a GitHub.
2. En Netlify: **Add new site → Import an existing project →** elige el repo.
3. Netlify lee `netlify-backend/netlify.toml` si pones **Base directory = `netlify-backend`**
   (o deja el `base` que ya trae el archivo). No hace falta configurar nada más.
4. Prueba: `https://TU-SITIO.netlify.app/api/config`

En local: `cd netlify-backend && npm install && npm run dev` (abre http://localhost:8888).

## Endpoints

| Ruta | Parámetros | Respuesta | Caché CDN |
|---|---|---|---|
| `GET /api/config` | — | configuración remota (`remote-config.json`) | 5 min |
| `GET /api/lyrics` | `track` (obligatorio), `artist`, `album`, `duration` (seg) | letra plana + LRC + `lines[{timeMs,text}]` desde LRCLIB | 1 día (404: 1 h) |
| `GET /api/fallback` | `audiusId`, o `track` + `artist` + `duration` | mejor coincidencia en Audius con `streamUrl` | 10 min |

`/api/fallback` consulta hasta 3 nodos de Audius en paralelo, con 2000 ms de timeout,
se queda con el primero que responde y cancela el resto. El audio nunca pasa por Netlify:
la app reproduce directamente `streamUrl`.
# omniPlay
