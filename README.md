# laboratorio

Repo desechable para practicar el flujo de trabajo del equipo: issues, ramas,
Pull Requests, reglas de `main` y Projects.

## Requisitos

- Node.js 20 o superior
- npm 10 o superior

## Cómo levantarlo en local

```bash
git clone https://github.com/MarquezLabs/laboratorio.git
cd laboratorio
npm install
npm run dev
```

## Variables de entorno

Copia `.env.example` a `.env` y llena los valores. **El archivo `.env` nunca se
commitea** — ya está en `.gitignore`.

| Variable | Para qué sirve |
|---|---|
| `DATABASE_URL` | Cadena de conexión a la base de datos |
| `SESSION_SECRET` | Llave para firmar las sesiones |

## Cómo colaborar

1. Toma un issue y asígnatelo.
2. Crea una rama desde `main` con nombre descriptivo: `feat/pantalla-login`, `fix/saldo-negativo`.
3. Commits separados por tipo: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`.
4. Abre un Pull Request. `main` está protegido: no acepta pushes directos.
5. El merge entra cuando el PR esté revisado.
