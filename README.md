# SecureSign - Enterprise E-Signature Platform 🎯

> Enterprise-grade electronic signature solution built on Google Workspace, replacing costly SaaS alternatives.

## 🎯 Resolver el Problema de Negocio

El cliente ("Freight Logistics Company") enfrentaba altos costos recurrentes con una solución de firma electrónica SaaS comercial (SignNow) para sus contratos de corretaje de carga ("Broker-Carrier Agreements"). El volumen de transacciones generaba costos de licenciamiento de ~$360 USD/mes, además de presentar integraciones rígidas que no se ajustaban perfectamente a su flujo de trabajo en Google Workspace y Microsoft 365.

**Desafíos:**
*   Costos operativos elevados y crecientes.
*   Falta de personalización de marca (white-labeling).
*   Procesos manuales para archivar los documentos firmados.

## 💡 Solución

**SecureSign** es una plataforma de firma electrónica *serverless* y *white-label* construida nativamente sobre la infraestructura de Google Workspace.

Permite:
1.  **Generación de Contratos**: Renderizado dinámico de PDFs basado en plantillas.
2.  **Firma Segura**: Interfaz web responsiva para firmar (dibujar o escribir) con validación de identidad mediante tokens.
3.  **Auditabilidad**: Logs automáticos en Google Sheets para cumplimiento normativo.
4.  **Almacenamiento Automático**: Organización automática de documentos firmados en Google Drive de la empresa.

**Resultado:** Eliminación del 100% de la factura de SaaS externa, con un sistema hecho a medida.

## 🛠️ Stack Tecnológico

| Capa | Tecnología | Propósito |
|------|------------|-----------|
| **Frontend** | HTML5, CSS3, Vanilla JS | UI responsiva, Canvas de firma, "Glassmorphism" Design |
| **Backend** | Google Apps Script (GAS) | Lógica de negocio, API Endpoints, Enrutamiento |
| **Base de Datos** | Google Sheets | Registro de sesiones, logs de auditoría y configuración |
| **Almacenamiento** | Google Drive API | Gestión de plantillas PDF y archivo documental |
| **Identidad** | Microsoft Graph API | Integración para validación de identidad corporativa |
| **Despliegue** | GAS Web App | Hosting serverless |

## 🏗️ Arquitectura

La arquitectura aprovecha el ecosistema de Google como una nube privada eficaz.

```mermaid
graph TD
    User[Usuario Externo / Carrier] -->|HTTPS + Token| WebApp[Web App (HTML/JS)]
    WebApp -->|AJAX| GAS[Google Apps Script Controller]
    
    subgraph Google Workspace Cloud
        GAS -->|Read/Write| Sheets[(Google Sheets DB)]
        GAS -->|Render/Save| Drive[(Google Drive Storage)]
        GAS -->|Auth/Email| Gmail[Gmail Service]
    end
    
    subgraph Integrations
        GAS -.->|Verify| MSGraph[Microsoft Graph API]
    end
```

## ✨ Funcionalidades Principales

-   **✍️ Firma Multi-modal**: Soporte para firma manuscrita (HTML Canvas con suavizado) o firma tipográfica generada.
-   **🎨 White-Label Total**: Motor de temas CSS dinámico (colores, logos, fuentes) controlados por configuración.
-   **🔒 Seguridad por Tokens**: Enlaces de firma de uso único (Burn-on-sign) y expiración automática.
-   **📄 Renderizado PDF**: Visualización de documentos PDF de alta fidelidad directamente en el navegador.
-   **💳 Paneles Flotantes**: UI contextual para capturar datos adicionales (ej. métodos de pago) durante la firma.
-   **📱 Mobile-First**: Experiencia optimizada para conductores/transportistas en dispositivos móviles.

### 🎯 Casos de Uso

Este sistema es adaptable a cualquier industria que requiera firmas electrónicas con validez legal:

| Industria | Ejemplo de Uso |
|-----------|----------------|
| **Logística / Freight** | Contratos de transporte, rate confirmations, BOLs |
| **Legal** | Contratos de representación, acuerdos de confidencialidad, poderes |
| **Inmobiliaria** | Contratos de arrendamiento, ofertas de compra, acuerdos de exclusividad |
| **Recursos Humanos** | Contratos laborales, NDAs, políticas de empresa |
| **Salud** | Consentimientos informados, autorizaciones de tratamiento |
| **Educación** | Matrículas, permisos de excursión, acuerdos de becas |
| **Servicios Profesionales** | Propuestas comerciales, contratos de consultoría, SLAs |

### 🔐 Cumplimiento Legal

El sistema captura metadata esencial para validar la autenticidad de las firmas:

| Dato | Propósito Legal |
|------|-----------------|
| **Timestamp UTC** | Prueba del momento exacto de firma |
| **Dirección IP** | Identificación del origen de la firma |
| **User Agent** | Dispositivo y navegador utilizado |
| **Hash del documento** | Integridad - detecta alteraciones post-firma |
| **Correo electrónico** | Identificación del firmante |
| **Geolocalización** (opcional) | Ubicación al momento de firmar |

Esta metadata cumple con estándares de firma electrónica simple y puede complementarse para firma electrónica avanzada según requisitos jurisdiccionales.

## 📊 Resultados / Métricas

*   **Ahorro Financiero**: ~$4,300 USD anuales en licencias de software eliminadas.
*   **Eficiencia**: Reducción del tiempo de archivado de 10 min a 0 min (completamente automatizado).
*   **Adopción**: Usado activamente para el procesamiento diario de acuerdos de transporte.

## 📸 Screenshots

*(Ver carpeta `docs/screenshots/` para más detalles)*


## 🔒 Nota sobre el Código

Este repositorio es un **showcase** arquitectónico y funcional. El código fuente implementación productiva es propiedad privada.

Debido a que el sistema maneja acuerdos legales sensibles e integraciones internas profundas, el código no se distribuye públicamente.

Para consultas técnicas sobre cómo implementar soluciones similares en Google Apps Script, ver [CONTACT.md](CONTACT.md).

## 👤 Autor

**Renato**
*Experto en Automatización de Procesos y Desarrollo Full-Stack*

- [GitHub](https://github.com/NatoG93)
