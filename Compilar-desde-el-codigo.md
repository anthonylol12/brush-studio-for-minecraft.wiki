# Compilar desde el código

## Requisitos

- [Node.js](https://nodejs.org/) 22 o superior.
- [Git](https://git-scm.com/).

## Pasos

```bash
git clone https://github.com/anthonylol12/brush-studio-for-minecraft.git
cd brush-studio-for-minecraft
npm install
npm start
```

`npm start` compila la interfaz con Vite y abre la app en Electron.

> Con npm 11, si Electron no se descarga solo, ejecute `node node_modules/electron/install.js`.

## Otros comandos

| Comando | Qué hace |
|---|---|
| `npm run dev` | Interfaz en el navegador, con recarga automática |
| `npm test` | Pruebas unitarias (Vitest) |
| `npm run test:e2e` | Pruebas end-to-end sobre la app real (Playwright) |
| `npm run dist` | Instalador de Windows en `release/` |
| `npm run icon` | Regenera el icono desde `build/icon.svg` |

## Contribuir

- No se añaden comandos sin una fuente oficial: véase `docs/GUIA_ADAPTADORES.md`.
- Abra un [issue](https://github.com/anthonylol12/brush-studio-for-minecraft/issues) antes de cambios grandes.

Licencia: MIT.
