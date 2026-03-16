
# Proyecto: CanIRun

**Objetivo:** CLI distribuible vía Homebrew que permite evaluar qué modelos de IA se pueden ejecutar en un sistema local según hardware y frameworks disponibles. La CLI está escrita en **TypeScript**, compilada a Node.js, y empaquetada para que el usuario final solo haga `brew install canirun` y funcione automáticamente.

---

## Etapa 1: MVP (Mínimo Producto Viable)

**Objetivo:** lanzar un CLI funcional usando TypeScript, distribuible con Homebrew.

### Features
1. CLI básica:
   - `canirun --list`: lista modelos compatibles
   - `canirun --model <model_name>`: evalúa compatibilidad de un modelo específico
2. Detectar hardware local:
   - CPU, cores
   - RAM
   - GPU(s) y VRAM
3. Integración con **Hugging Face Hub API**:
   - Obtener listado de modelos populares
   - Filtrar por tamaño y tipo de tarea
4. Motor de compatibilidad:
   - Compara requisitos del modelo vs hardware local
   - Salida simple en terminal con símbolos: ✔ ⚠ ❌
5. Exportación opcional:
   - `--json` para output automatizable

### Tecnologías
- Lenguaje: **TypeScript** (compilado a Node.js)
- Runtime: Node.js 20+
- Librerías:
  - `systeminformation` o `os` (CPU, RAM)
  - `gpu-info` / `nvidia-smi-parser` (GPU)
  - `node-fetch` o `axios` (API Hugging Face)
  - `commander.js` o `oclif` (flags CLI)
- Distribución:
  - **Homebrew fórmula** que instala Node si no está presente
  - Homebrew ejecuta `npm install` y compila TypeScript (`tsc`) durante build
  - Usuario final solo hace `brew install canirun`

### Testing MVP
1. Unit tests:
   - Detectores de CPU, RAM y GPU
   - Función de scoring de compatibilidad
2. Integration tests:
   - Consulta Hugging Face API y parseo JSON
   - Test de CLI con distintos flags
3. Mock tests:
   - Simular hardware diferente para verificar scoring

**Tiempo estimado:** 2 semanas

---

## Etapa 2: Ready for Production

**Objetivo:** CLI estable, distribuible vía Homebrew, con features completas y testing exhaustivo.

### Features
1. CLI completo:
   - Filtrado por framework instalado (`--framework torch/tf/jax`) si se detecta bindings JS/Node
   - Compatibilidad con múltiples GPUs
   - Batch size estimado y notas de ejecución
   - Exportar resultados en JSON, CSV o Markdown
   - `--share` opcional para generar link web (si se agrega frontend)
2. Base de datos interna de modelos:
   - Integración con Hugging Face + MakeHub / ParrotRouter para catálogo más amplio
   - Metadata: VRAM, RAM, tareas, requerimientos especiales
   - Actualización periódica
3. Optimización CLI:
   - Cache local de resultados
   - Autocompletado de modelos (`tab completion`)
4. Logging y errores:
   - Manejo de errores de API
   - Mensajes claros para incompatibilidad
5. Distribución vía Homebrew:
   - Fórmula Homebrew con versión específica (`x.x.x`)
   - Instala Node si no existe
   - Ejecuta `npm install` y `tsc` para compilar TypeScript
   - Crea binario CLI listo para ejecutar (`canirun`)

### Testing Ready for Production
1. Unit tests:
   - Todas las funciones de parsing, scoring y detectores
2. Integration tests:
   - API Hugging Face + parsing
   - Detectores de hardware en distintos OS (Linux, macOS)
3. E2E tests:
   - CLI completo, flags y exportaciones
   - Simulación de hardware variable usando mocks
4. Performance tests:
   - CLI <1s para lista de modelos básica
   - Cache efectiva
5. Regression tests:
   - Nuevos modelos agregados a catálogo
   - Cambios en scoring

### Tecnologías adicionales
- CLI: TypeScript + Commander.js / Oclif para flags y autocompletion
- Testing: `jest` o `vitest`, mocks para hardware y API
- CI/CD: GitHub Actions (tests + lint + build de paquete Homebrew)
- Distribución: Homebrew + NPM para dependencias internas

**Tiempo estimado:** 4–6 semanas

---

## Roadmap por etapas resumido

| Etapa | Duración | Entregables | Testing |
|---|---|---|---|
| MVP | 2 semanas | CLI TypeScript básico, hardware detect, Hugging Face integration, scoring, Homebrew fórmula mínima | Unit + integration + mock tests |
| Ready for Production | 4–6 semanas | CLI completo, JSON/CSV export, framework detection, cache, logging, Homebrew fórmula lista para producción | Unit + integration + E2E + performance + regression tests |
