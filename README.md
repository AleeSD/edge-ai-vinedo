# Edge AI — Viñedo Ica
Sistema de monitoreo climático con Edge AI · RHSOFTTech · Spec-Kit CECPT

## Requisitos
- Navegador moderno (Chrome, Firefox, Edge, Safari)
- Conexión a internet (para Google Fonts, Tailwind CDN y el Asistente IA)

## Cómo ejecutar

### Opción 1 — Doble clic (más simple)
Abre el archivo `index.html` directamente en tu navegador.

### Opción 2 — Servidor local con Python (recomendado)
```bash
cd edge-ai-vinedo
python -m http.server 8080
# Luego abre: http://localhost:8080
```

### Opción 3 — Servidor local con Node.js
```bash
npx serve .
# O con live-server:
npx live-server --port=8080
```

## Vistas del sistema

| Vista | Descripción |
|-------|-------------|
| **Pipeline** | 10 tareas del Spec-Kit con logs en tiempo real. Botones: Ejecutar todo, Siguiente tarea, Reiniciar. |
| **Resultados** | Métricas comparativas modelo base vs podado, gráfico de épocas, tabla T-09, exportar CSV. |
| **Asistente** | Chat técnico con Claude (requiere internet). Conoce el estado del pipeline y las métricas. |

## Flujo de uso
1. Abre la app → vista **Pipeline**
2. Haz clic en **"Ejecutar todo"** para correr las 10 tareas en secuencia
3. O usa **"Siguiente tarea"** para avanzar paso a paso
4. Navega a **Resultados** para ver las métricas cuando llegues a T-06 y T-08
5. Usa **Asistente** para consultas técnicas en cualquier momento

## Tareas del pipeline

| ID | Label | Descripción |
|----|-------|-------------|
| T-01 | ENV | Configurar entorno: tensorflow, tfmot, pandas |
| T-02 | DATA | Cargar DailyDelhiClimateTrain.csv |
| T-03 | LABEL | Generar etiquetas binarias por percentiles 5/95 |
| T-04 | WINDOW | Ventanas deslizantes WINDOW_SIZE=4 |
| T-05 | SCALE | MinMaxScaler sobre X_train |
| T-06 | MODEL | Entrenar Dense [8→32→16→1] — accuracy ≥85% |
| T-07 | PRUNE | Pruning magnitud sparsity=50% |
| T-08 | STRIP | Strip pruning — accuracy podado ≥80% |
| T-09 | COMPARE | Tabla comparativa → comparacion_modelos.csv |
| T-10 | TFLITE | Exportar TFLite — tamaño ≤50% del base |

## Diseño
- Fuente: Plus Jakarta Sans + JetBrains Mono
- Paleta: Blanco · Celeste pastel (#E6F1FB, #378ADD) · Morado pastel (#EEEDFE, #7F77DD) · Verde pastel (#EAF3DE)
- Framework CSS: Tailwind CSS (CDN)
- Diseño: Stitch AI · Implementación: Claude Sonnet
