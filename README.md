# Cheil BI · Scrum Command Center

Dashboard ejecutivo para el equipo Scrum de Cheil BI, conectado a Google Sheets.

## Stack

- **React 18** + **Vite**
- **React Router v6** — navegación entre vistas
- **Recharts** — gráficas (barras, pie, treemap, radar)
- **Lucide React** — iconografía
- **Google Sheets API v4** — backend de datos con CRUD completo
- **DM Sans + DM Serif Display** — tipografía

---

## Instalación

```bash
npm install
```

---

## Configuración de Google Sheets

### 1. Crear el Google Sheet

Crea un spreadsheet con **4 hojas** con estas columnas exactas:

**Team**
```
Name | Role | RoleDesc | Status | StatusLabel | Done | InProgress | Todo
```

**Tasks**
```
Id | MemberName | Title | Description | Stakeholder | Sprint | Status | BigTicketId
```

**Epics**
```
Code | Summary | Workstream | Status
```

**BigTickets**
```
Id | MemberName | Title | Stakeholder | Priority | Status | EpicCode | Sprint
```

### 2. Obtener API Key

1. Ve a [Google Cloud Console](https://console.cloud.google.com)
2. Crea un proyecto → Habilita **Google Sheets API**
3. Crea credenciales → **API Key**
4. Restringe la key a Google Sheets API + tu dominio

### 3. Configurar variables de entorno

```bash
cp .env.example .env
```

Edita `.env`:
```env
VITE_GOOGLE_API_KEY=tu_api_key_aqui
VITE_SPREADSHEET_ID=id_del_spreadsheet
VITE_SHEET_TEAM=Team
VITE_SHEET_TASKS=Tasks
VITE_SHEET_EPICS=Epics
VITE_SHEET_BIGTICKETS=BigTickets
VITE_APP_SPRINT=26W17
```

> El Spreadsheet ID está en la URL: `https://docs.google.com/spreadsheets/d/{SPREADSHEET_ID}/edit`

> **Nota**: Sin API Key configurada, el app funciona en modo demo con datos de ejemplo.

### 4. Permisos de escritura (CRUD)

Para que CREATE/UPDATE/DELETE funcionen desde el navegador, necesitas **OAuth 2.0** en lugar de API Key (las API keys son solo lectura). 

**Opciones:**
- **Para uso interno/admin**: Usar Google Apps Script como middleware
- **Para producción**: Implementar OAuth flow con `gapi.auth2`
- **Alternativa simple**: Usar el [Google Sheets Apps Script Web App](https://developers.google.com/apps-script/guides/web)

---

## Ejecutar en desarrollo

```bash
npm run dev
```

Abre http://localhost:3000

---

## Build para producción

```bash
npm run build
```

Deploy en Netlify: conecta el repo y configura las variables de entorno en el panel de Netlify.

---

## Estructura del proyecto

```
src/
├── components/
│   ├── layout/
│   │   ├── Sidebar.jsx / .css      # Navegación lateral
│   │   └── Topbar.jsx / .css       # Barra superior
│   └── ui/
│       └── Modal.jsx / .css        # Modal reutilizable CRUD
├── context/
│   └── DataContext.jsx             # Estado global + integración Google Sheets
├── pages/
│   ├── Overview.jsx / .css         # Dashboard principal con KPIs y gráficas
│   ├── Team.jsx / .css             # CRUD equipo + cards con workload
│   ├── Tasks.jsx                   # CRUD tareas + charts
│   ├── BigTickets.jsx / .css       # CRUD big tickets + vista tabla/chart
│   ├── Epics.jsx / .css            # CRUD épicas + treemap workstreams
│   └── Report.jsx                  # Generador de reporte HTML/PDF
├── services/
│   ├── googleSheetsService.js      # API Google Sheets (CRUD completo)
│   └── mockData.js                 # Datos de demo para desarrollo
├── utils/
│   └── utils.js                    # Helpers, colores, config de estados
└── styles/
    └── globals.css                 # Variables CSS + estilos base
```

---

## Vistas del dashboard

| Vista | Ruta | Descripción |
|-------|------|-------------|
| Overview | `/` | KPIs globales, gráficas de distribución, tabla de big tickets activos |
| Equipo | `/team` | Cards por colaborador con workload, modal de detalle, CRUD |
| Tareas | `/tasks` | Tabla con filtros, CRUD, gráficas por miembro y estado |
| Big Tickets | `/big-tickets` | Vista tabla y gráfica, CRUD, filtros por prioridad/estado |
| Épicas | `/epics` | Agrupadas por workstream, treemap, CRUD |
| Reporte | `/report` | Generador de reporte ejecutivo HTML exportable como PDF |

---

## Exportar como PDF

1. Ve a `/report`
2. Selecciona el sprint y el colaborador (o todo el equipo)
3. Haz clic en "Exportar"
4. Abre el archivo `.html` descargado en Chrome
5. `Ctrl+P` → **Guardar como PDF**
