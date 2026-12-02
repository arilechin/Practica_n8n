# Changelog — SnackCheck

Todos los cambios importantes del proyecto. Fecha de trabajo: 2026-12-02.

## [0.1.0] — 2026-12-02

### Añadido
- Webhook (POST) con Respond = "Using 'Respond to Webhook' Node".
- Validación del código de barras (solo dígitos, largo 8 a 14) y `IF - Código Válido`.
- Consulta a Open Food Facts v2 (`fields=product_name,brands,nutriscore_grade,nutriments`, header `User-Agent: SnackCheck/1.0`, on error: continue).
- `IF - Producto Encontrado` (`$json.status = 1`).
- Clasificación por 100 g: semáforo (azúcar > 22.5 g, sal > 1.5 g, grasa > 17.5 g), nivel de azúcar, Nutri-Score, veredicto = el peor de los dos y `datos insuficientes` si faltan nutrientes.
- Paso con IA: Basic LLM Chain + Groq Chat Model (`openai/gpt-oss-120b`, credencial "Groq account"). Solo redacta el mensaje (máx. 2 frases).
- Respuestas: 200 (veredicto + mensaje), 404 (producto no encontrado) y 400 (código inválido).
- Documentación: README, TEST_LOG, CHANGELOG y diagrama del flujo.

### Cambiado
- El Webhook pasó de "Immediately" a "Using 'Respond to Webhook' Node"; con "Immediately" daba error 500 ("Unused Respond to Webhook node").
- Modelo de Groq: `llama-3.3-70b-versatile` no aparece en la cuenta de Groq. Se usó `openai/gpt-oss-120b`, que sí aparece.

### Pendiente
- Publicar el workflow y usar la Production URL.
- Probar TC-003 (no encontrado), TC-004 (vacío) y TC-005 (15 dígitos).
