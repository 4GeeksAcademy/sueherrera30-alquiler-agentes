# SPECS.md - Panel de Administración AgentHub

## 1. Descripción del Producto
**AgentHub** es una plataforma SaaS donde las empresas pueden alquilar agentes de IA (asistentes inteligentes preconfigurados equipados con distintas skills) para tareas de negocio específicas. 
**El usuario administrador** utilizará este panel interno para visualizar métricas clave, gestionar el registro de usuarios y agentes, administrar el catálogo de skills, revisar los contratos de alquiler y depurar errores del sistema.

## 2. Stack Tecnológico y Restricciones
* **HTML:** HTML5 semántico (`section`, `table`, `nav`, `header`, `main`) en un único archivo `index.html` (o varios enlazados) para el prototipo.
* **CSS:** Tailwind CSS cargado exclusivamente vía CDN. Sin archivos CSS externos ni estilos en línea.
* **JavaScript:** Exclusivamente JavaScript vanilla. Sin frameworks (React, Vue, etc.), sin jQuery y sin herramientas de build.
* **Restricciones de Datos:** Todos los datos deben estar hardcodeados. **Importante:** Los datos deben ser consistentes entre secciones (el mismo nombre de agente ficticio debe aparecer en Gestión de agentes, Contrataciones y Log de errores).
* **Diseño:** El layout debe ser usable y 100% responsivo en viewports de escritorio, tablet y móvil.

---

## 3. Especificaciones por Sección

### 1. Dashboard
1. Cuatro tarjetas de métricas en una cuadrícula responsive, cada una con un icono, una etiqueta ("Ingresos totales", "Pérdidas por descuentos", "Agentes activos", "Agentes fallando") y un valor numérico hardcodeado.
2. Las tarjetas utilizan colores de acento distintos por tipo de métrica y presentan una sombra sutil para efecto de elevación.
3. Debajo de las tarjetas, un área (div) de ancho completo con borde discontinuo representa el gráfico de actividad semanal.

### 2. Gestión de Usuarios
1. Una tabla semántica que muestra al menos **5 filas** de usuarios hardcodeados, mostrando nombre, email, plan y un badge de estado.
2. Cada fila contiene un dropdown de acciones activado con "⋮", que incluye las opciones "Ver detalle" y "Eliminar".
3. Al hacer clic en "Ver detalle", se abre un modal overlay con el registro completo del usuario. El modal se cierra mediante su botón de cierre interno y al hacer clic en el backdrop.

### 3. Gestión de Agentes
1. Un listado vertical con al menos **4 agentes**, cada uno mostrando nombre, propietario, badge de estado y una lista de skills colapsada por defecto.
2. Hacer clic en el control expandible revela las skills del agente con una **transición suave y visible**; volver a hacer clic las colapsa.
3. Cada agente tiene un dropdown ("⋮") con "Configurar" y "Eliminar". "Configurar" abre un modal con el prompt de sistema del agente dentro de un `<textarea>` editable.

### 4. Skills (Catálogo)
1. Un catálogo en cuadrícula de al menos **4 skills**, cada una mostrando nombre, descripción breve y el número de agentes que la tienen habilitada.
2. La sección incluye una breve explicación dentro del panel sobre qué es una "skill" en el contexto de AgentHub.
3. Cada skill tiene un dropdown ("⋮") con "Ver detalle" y "Eliminar". (La opción "Ver detalle" abre un modal overlay con la información completa de la skill).

### 5. Contrataciones de Agentes
1. Una tabla con al menos **4 contratos**, mostrando cliente, agente, skills contratadas, fechas de inicio/fin e importe pagado.
2. Cada fila tiene un dropdown ("⋮") de acciones.
3. Al hacer clic en "Ver detalle", se abre un modal con el desglose completo del contrato, incluyendo las skills desglosadas y sus precios individuales.

### 6. Log de Errores
1. Un feed de registros simulado con al menos **6 entradas** de error hardcodeadas, mostrando timestamp (en fuente monoespaciada), nombre del agente, badge de tipo de error con código de color, y descripción breve.
2. Las entradas tienen un diseño tipo consola con fondo ligeramente contrastante y borde izquierdo.
3. Cada entrada tiene un dropdown ("⋮") con "Ver detalle" y "Marcar como resuelto". (La opción "Ver detalle" abre un modal overlay con la traza del error).

---

## 4. Inventario de Componentes
Lista de componentes UI reutilizables que aparecen en múltiples secciones:
* **Sidebar persistente:** Navegación lateral con enlaces a las seis secciones y un **indicador de sección activa**.
* **Toggle de Modo Oscuro:** Botón en la top bar que alterna el esquema de colores.
* **Badge de estado / categoría:** Indicador visual tipo píldora con color de fondo y texto.
* **Dropdown de acciones ("⋮"):** Menú contextual oculto.
* **Modal Overlay:** Tarjeta flotante centrada con fondo semitransparente bloqueante (backdrop).
* **Lista colapsable:** Acordeón con transición suave nativa o controlada por JS.

