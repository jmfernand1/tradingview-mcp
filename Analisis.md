# Análisis de Seguridad — TradingView MCP

**Fecha del análisis:** 2026-04-18
**Rama:** `claude/security-audit-analysis-Gjil4`
**Alcance:** Auditoría completa de código malicioso, exfiltración de datos y riesgos de instalación

---

## Veredicto Final

### ✅ **SEGURO DE INSTALAR Y USAR — Riesgo BAJO**

El proyecto **TradingView MCP** es una herramienta legítima de automatización local que se conecta a la aplicación de escritorio de TradingView mediante el protocolo **Chrome DevTools Protocol (CDP)** en `localhost:9222`. No se encontró código malicioso, exfiltración de datos, ni comportamientos ocultos.

---

## Resumen Ejecutivo

| Aspecto | Resultado |
|---------|-----------|
| ¿Contiene código malicioso? | ❌ NO |
| ¿Envía datos a servidores externos desconocidos? | ❌ NO |
| ¿Roba credenciales, cookies o archivos sensibles? | ❌ NO |
| ¿Tiene telemetría o analíticas ocultas? | ❌ NO |
| ¿Código ofuscado o minificado? | ❌ NO |
| ¿Ejecuta comandos arbitrarios del sistema? | ❌ NO |
| ¿Tiene minero de cripto / keylogger / backdoor? | ❌ NO |
| ¿Scripts `postinstall` sospechosos? | ❌ NO |

---

## 1. Análisis de Dependencias

### Dependencias directas (solo 2):
- **`@modelcontextprotocol/sdk` v1.12.1** — SDK oficial de Anthropic para MCP. Legítimo.
- **`chrome-remote-interface` v0.33.2** — Cliente oficial de CDP. Licencia Apache 2.0. Legítimo.

### Dependencias transitivas (~30):
Todas son paquetes reconocidos del registro oficial de npm: Express, Hono, CORS, zod, ajv, jose, pkce-challenge, cross-spawn, etc.

### Conclusión:
- ✅ Sin **typosquatting** detectado
- ✅ Sin scripts `postinstall` maliciosos en `package.json`
- ✅ `package-lock.json` fija versiones explícitas
- ✅ Ningún paquete aparece en listas de paquetes maliciosos conocidos

---

## 2. Conexiones de Red

### Endpoints externos detectados (TODOS legítimos):

| Endpoint | Propósito | Credenciales | Riesgo |
|----------|-----------|--------------|--------|
| `http://localhost:9222/json/*` | CDP local de TradingView Desktop | Ninguna | ✅ Local |
| `https://symbol-search.tradingview.com/` | Búsqueda pública de símbolos | Ninguna | ✅ Oficial |
| `https://pine-facade.tradingview.com/` | Gestión de scripts Pine del usuario | Cookies del usuario | ✅ Oficial |
| `https://pricealerts.tradingview.com/list_alerts` | Alertas del usuario | Cookies del usuario | ✅ Oficial |

### Puntos clave:
- **NO** hay conexiones a servidores controlados por terceros
- **NO** hay exfiltración de datos hacia dominios extraños
- Se usa `credentials: 'include'` solo para APIs **oficiales de TradingView** (usa las cookies del propio navegador del usuario, no las roba)
- **NO** se envían datos del gráfico, claves, ni información personal fuera del equipo

### Archivos:
- `src/connection.js:91` — CDP local
- `src/core/chart.js:225` — búsqueda de símbolos
- `src/core/alerts.js:78` — alertas
- `src/core/pine.js:190, 546, 567, 593` — Pine facade

---

## 3. Acceso al Sistema de Archivos

### Lecturas:
- Rutas del binario de TradingView según sistema operativo (macOS, Windows, Linux)
- Variables de entorno estándar: `HOME`, `LOCALAPPDATA`, `PROGRAMFILES`

### Escrituras:
- Solamente capturas de pantalla en `./screenshots/tv_*.png` dentro del propio proyecto

### Lo que **NO** hace:
- ❌ NO lee `~/.ssh/`, `~/.aws/`, ni claves privadas
- ❌ NO lee cookies del navegador ni almacenes de contraseñas
- ❌ NO accede a llavero del sistema (keychain)
- ❌ NO lee wallets de criptomonedas
- ❌ NO lee `/etc/passwd` ni ficheros del sistema

---

## 4. Ejecución de Procesos

| Proceso | Motivo | Riesgo |
|---------|--------|--------|
| Launch de TradingView con `--remote-debugging-port=9222` | Iniciar la app con CDP | ✅ Acción explícita del usuario |
| `which tradingview` / `where TradingView.exe` | Localizar binario | ✅ Solo lectura |
| `pkill -f TradingView` / `taskkill` | Cerrar proceso existente (solo si `kill_existing: true`) | ✅ Opt-in |
| `mdfind` (macOS) | Búsqueda por metadatos | ✅ Solo lectura |

### Prevención de inyección:
- Las entradas de usuario (símbolos, fechas, código Pine) se escapan con `safeString()` (`JSON.stringify`) en `src/connection.js:36-38`
- **NO** se usa `eval()` ni `new Function()` con input del usuario

---

## 5. Ejecución de Código e Inyección

- Uso legítimo de `Runtime.evaluate()` del CDP para ejecutar JavaScript en el contexto de la página de TradingView (equivalente a abrir las DevTools del navegador)
- Validación con esquemas **Zod** en la capa MCP
- Plantillas literales siempre con escape apropiado
- ✅ **Sin vectores de inyección de código detectados**

---

## 6. Criptografía y Datos Sensibles

- ❌ **No** hay API keys, tokens ni passwords codificados en el código
- ❌ **No** se almacenan credenciales localmente
- ✅ El único uso de `Buffer.from(..., 'base64')` es para decodificar las capturas de pantalla provenientes de CDP (legítimo)
- ✅ El hashing (`JSON.stringify`) se usa solo para deduplicar eventos de streaming

---

## 7. Ofuscación

- ✅ Código completamente legible y comentado (~4.000 líneas de JavaScript)
- ✅ Sin minificación, sin empaquetado tipo webpack
- ✅ Sin cadenas codificadas en base64/hex ocultando URLs
- ✅ Sin `require()` dinámicos extraños

---

## 8. Telemetría / Analíticas

Búsqueda de patrones: `analytics`, `tracking`, `telemetry`, `beacon`, `mixpanel`, `segment`, `amplitude`

**Resultado: 0 coincidencias.**

No se envían métricas de uso, errores, ni ningún dato a servidores de terceros.

---

## 9. Patrones de Malware Comunes

| Patrón | ¿Encontrado? |
|--------|--------------|
| Minero de criptomonedas (CPU intensivo) | ❌ NO |
| Keylogger (captura global de teclado) | ❌ NO |
| Robo de credenciales (interceptar campos de password) | ❌ NO |
| Shell reversa (outbound RCE) | ❌ NO |
| Backdoor / acceso remoto oculto | ❌ NO |
| Gusano / autorreplicación | ❌ NO |
| Ransomware / cifrado de archivos | ❌ NO |

---

## 10. ¿Qué hace realmente el proyecto?

Es un **servidor MCP** (Model Context Protocol) que expone **68 herramientas** para que Claude pueda leer y controlar un gráfico de TradingView Desktop en vivo:

- Leer estado del gráfico, indicadores, precios OHLCV
- Cambiar símbolo / timeframe / tipo de gráfico
- Editar y compilar scripts en Pine Script
- Usar el modo Replay para practicar trading (simulado, no real)
- Tomar capturas de pantalla
- Gestionar alertas y dibujos

**No ejecuta operaciones reales de trading en cuentas con dinero real.** Es una herramienta de automatización de UI y análisis.

---

## Precauciones Recomendadas (buenas prácticas)

Aunque el proyecto es seguro, se recomienda:

1. **No exponer el puerto 9222** fuera de `localhost` (nunca publicarlo en Internet)
2. **Revisar los Términos de Uso de TradingView** para asegurar que el uso cumple con sus políticas
3. **Mantener Node.js y TradingView actualizados**
4. **Instalar desde el repositorio oficial** y verificar el hash de commits si se clona manualmente
5. **Auditar los cambios** al actualizar a nuevas versiones

---

## Conclusión

El proyecto **TradingView MCP es seguro**. El código es transparente, las conexiones de red van únicamente a dominios oficiales de TradingView o a `localhost`, no existe telemetría, no se roban credenciales y no hay comportamientos maliciosos.

El único riesgo **no técnico** a considerar es el cumplimiento de los **Términos de Uso de TradingView**, responsabilidad del usuario final.

**Calificación de riesgo: 🟢 BAJO — Apto para instalación**
