# Arquitectura de SecureSign

## Visión General

SecureSign está diseñado bajo una arquitectura **Serverless Monolith** utilizando Google Apps Script como entorno de ejecución. Aprovecha servicios gestionados de Google (Drive, Sheets, Gmail) para eliminar la necesidad de mantenimiento de servidores, bases de datos tradicionales o infraestructura de almacenamiento.

El sistema prioriza la **seguridad** (enlaces tokenizados) y la **usabilidad** (experiencia de usuario fluida sin frameworks pesados).

## Componentes
  
### 1. Frontend (Cliente)
-   **Responsabilidad**: Presentar el documento, capturar la firma gráfica, y gestionar la interacción del usuario.
-   **Tecnología**: HTML5, CSS3 (Variables CSS para theming), Vanilla JavaScript.
-   **Bibliotecas Clave**: 
    -   `pdf.js` (renderizado de documentos).
    -   `fabric.js` o implementación nativa de Canvas (captura de trazos).
    -   Google Fonts (Inter, Dancing Script).

### 2. Backend Controller (Google Apps Script)
-   **Responsabilidad**: Orquestar el flujo de datos, validar tokens de seguridad, gestionar sesiones y comunicarse con las APIs de Google.
-   **Tecnología**: V8 Runtime de Google Apps Script.
-   **Módulos**:
    -   `Code.gs`: Endpoints HTTP (`doGet`, `doPost`).
    -   `ClientConfig.gs`: Gestión de configuración multi-tenant.
    -   `SigningController`: Lógica de validación y persistencia.

### 3. Capa de Datos (Google Sheets)
-   **Responsabilidad**: Persistencia estructurada de bajo costo y alta accesibilidad para el equipo de operaciones.
-   **Tablas**:
    -   **Session Log**: Estado de cada intento de firma (Tokens, IPs, Timestamps).
    -   **Compliance Audit**: Registro inmutable de documentos firmados.

### 4. Almacenamiento (Google Drive)
-   **Responsabilidad**: Almacenar plantillas PDF vírgenes y archivar los documentos finales firmados (PDF Flattening).
-   **Estructura**: Carpetas organizadas automáticamente por fecha/cliente.

## Flujo de Datos

### Proceso de Firma

1.  **Generación de Enlace**: El sistema genera un token único (UUID) asociado a un contrato y lo envía por correo.
2.  **Acceso**: El usuario hace clic en el enlace. GAS valida el token contra la base de datos (Sheets).
    *   *Si es válido*: Renderiza página de firma inyectando la configuración de marca.
    *   *Si expiró*: Muestra página de error.
3.  **Firma**: El usuario firma en el Canvas. Los vectores de la firma se convierten a Base64.
4.  **Envío**: El frontend envía el payload (Firma Base64 + Metadata) al backend mediante `google.script.run`.
5.  **Procesamiento**:
    *   El backend incrusta la imagen de la firma en el PDF original.
    *   Genera un documento final "aplanado" (solo lectura).
    *   Guarda el archivo en Google Drive.
    *   Actualiza el estado en Google Sheets y revoca el token.
    *   Envía notificaciones de correo (Gmail API / MS Graph).

## Decisiones de Diseño

### ¿Por qué Google Apps Script?
Para un volumen de ~50-500 contratos al mes, GAS ofrece un coste operativo bajo y una integración nativa de primera clase con Drive y Sheets.

### ¿Por qué Vanilla JS en lugar de React/Vue?
La aplicación es una "Single Page" funcionalmente simple pero visualmente rica. Evitar un proceso de compilación (Webpack/Vite) simplifica el despliegue directo en GAS y reduce el "Cold Start" de la aplicación. CSS Variables permiten un white-labeling instantáneo sin recompilar.

### ¿Por qué Google Sheets como DB?
Permite al equipo de operaciones (no técnico) auditar, buscar y verificar estados de firma en tiempo real utilizando una herramienta que ya dominan, sin necesidad de construir paneles administrativos complejos.
