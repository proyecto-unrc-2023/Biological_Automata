# Biological Automata

Aplicación web de autómatas celulares inspirada en el **Juego de la Vida de Conway**. En lugar de aplicar únicamente las reglas clásicas de nacimiento, supervivencia y muerte, propone una simulación biológica propia: bacterias y agentes que interactúan en un tablero, con reglas configurables de reproducción, infección, recuperación y sobrepoblación.

> **Nota:** es una implementación original inspirada en los autómatas celulares y en Conway; no es una reproducción exacta de las reglas clásicas del Juego de la Vida.

## Características

- Simulación sobre un tablero de celdas de **12 × 17**.
- Dos modos de juego: **antibióticos** y **bacteriófagos**.
- Configuración de los puntos de aparición, cantidades y frecuencia de generación de entidades.
- Parámetros avanzados, como reproducción, recuperación, mutación, infección, explosión y sobrepoblación, según el modo seleccionado.
- Registro e inicio de sesión de usuarios.
- Visualización de la simulación con controles para pausar, cambiar la velocidad y finalizar la partida.
- Captura del tablero como imagen PNG.

## Tecnologías

- **Frontend:** React 18 y Create React App.
- **Backend:** Python, Flask y Flask-RESTful.
- **Persistencia:** Flask-SQLAlchemy y SQLite en la configuración de desarrollo.
- **Pruebas:** pytest y Behave.

## Requisitos

- Python y `pip`.
- Node.js y npm.

## Instalación y ejecución

Cloná el repositorio y entrá a la carpeta del proyecto:

```bash
git clone https://github.com/proyecto-unrc-2023/Biological_Automata.git
cd Biological_Automata
```

### Backend

En una terminal, creá un entorno virtual, instalá las dependencias e iniciá Flask:

```bash
python -m venv .venv
```

Activá el entorno virtual:

```bash
# Linux / macOS
source .venv/bin/activate

# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

Instalá las dependencias e iniciá el servidor:

```bash
pip install -r requirements.txt
python app.py
```

El frontend espera que la API esté disponible en `http://localhost:5000`.

### Frontend

En otra terminal, desde la raíz del repositorio:

```bash
cd client
npm install
npm start
```

La aplicación web se abrirá en [http://localhost:3000](http://localhost:3000).

## Uso

1. Registrate o iniciá sesión.
2. Elegí el modo de simulación: antibióticos o bacteriófagos.
3. Configurá las posiciones de aparición y los parámetros de la partida.
4. Iniciá la simulación y observá cómo evolucionan las entidades en el tablero.
5. Usá los controles para pausar, ajustar la velocidad o finalizar. También podés guardar una captura del tablero en PNG.

## API del backend

Las rutas de la API están agrupadas bajo el prefijo `/game`:

| Método | Ruta | Descripción |
| --- | --- | --- |
| `POST` | `/game/register` | Registra un usuario. |
| `POST` | `/game/login` | Inicia sesión. |
| `GET` | `/game/logout` | Cierra la sesión. |
| `POST` | `/game/newgame` | Configura e inicia una partida. |
| `GET` | `/game/refreshgame/<game_id>` | Avanza la simulación y devuelve el estado del tablero. |
| `GET` | `/game/stopgame/<game_id>` | Finaliza una partida. |

## Pruebas

Desde la raíz del repositorio, con las dependencias de Python instaladas:

```bash
pytest
```

Las pruebas de aceptación escritas con Behave pueden ejecutarse con:

```bash
behave
```

Para ejecutar las pruebas del frontend:

```bash
cd client
npm test
```

## Estructura del proyecto

```text
.
├── app/                 # Aplicación Flask y rutas de la API
├── client/              # Interfaz web en React
├── models/logic/        # Reglas y entidades de la simulación
├── Schemas/             # Esquemas de serialización
├── features/            # Pruebas de aceptación con Behave
├── test/                # Pruebas del backend
├── requirements.txt     # Dependencias de Python
└── app.py               # Punto de entrada del backend
```

## Autores

- Alvarez Yanina
- Buchieri Giovanni
- Ferreyra Dario
- Guzman Uriel
- Riberi Kevin
- Vazquez Santiago

## Licencia

Este proyecto se distribuye bajo la licencia [MIT](LICENSE).
