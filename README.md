# ¿Es saludable este snack? — Una automatización que verifica nutrición

**Estudiante:** Ariadna Lechin · **GitHub:** arilechin · **Repo:** AI-engineer
**Programa:** 4Geeks Academy, AI Engineer (prework, proyecto final) · **Fecha:** 2026-12-02
**Herramienta:** n8n cloud · **Workflow:** `SnackCheck`

## ¿Qué hace?

Recibe el código de barras de un snack, busca el producto en [Open Food Facts](https://world.openfoodfacts.org/), calcula si es **saludable, moderado o no saludable** con reglas fijas y devuelve el resultado en JSON, con un mensaje corto escrito por una IA (Groq).

**Importante:** la IA solo redacta el mensaje (máximo 2 frases). **Nunca decide el veredicto**: lo decide el nodo de código con la regla de abajo.

## Diagrama del flujo

![Diagrama del flujo](diagrama_flujo.png)

(Fuente editable: `diagrama_flujo.mmd`, formato Mermaid.)

## Cómo funciona, paso a paso

| # | Nodo | Qué hace |
|---|---|---|
| 1 | Webhook (POST) | Recibe `{"barcode":"..."}`. Respond = "Using 'Respond to Webhook' Node". |
| 2 | Code - Validar Código de Barras | Revisa que solo tenga dígitos y entre 8 y 14 de largo. |
| 3 | IF - Código Válido | Si es inválido → `Respond - Código Inválido` (400). Si es válido, sigue. |
| 4 | HTTP Request | GET a `https://world.openfoodfacts.org/api/v2/product/{barcode}` con `fields=product_name,brands,nutriscore_grade,nutriments` y el header `User-Agent: SnackCheck/1.0`. Si hay error, continúa (on error: continue). |
| 5 | IF - Producto Encontrado | Revisa `$json.status = 1`. Si no → `Respond - Producto No Encontrado` (404). |
| 6 | Code - Clasificar Producto | Aplica la regla y calcula el veredicto. |
| 7 | LLM - Redactar Mensaje | Basic LLM Chain + Groq Chat Model (`openai/gpt-oss-120b`, credencial "Groq account"). Redacta el mensaje. |
| 8 | Respond - Enviar Veredicto | Devuelve 200 con el JSON del clasificador + `mensaje`. |

## Regla de clasificación (por 100 g)

**Semáforo de nutrientes**

| Nutriente | Se considera alto si |
|---|---|
| Azúcar | > 22.5 g |
| Sal | > 1.5 g |
| Grasa | > 17.5 g |

**Nivel de azúcar:** `bajo` < 5 g · `medio` ≤ 22.5 g · `alto` > 22.5 g.

**Nutri-Score:** a o b = saludable · c = moderado · d o e = no saludable.

**Veredicto final:** el **peor** entre la lectura del semáforo y la del Nutri-Score.
Si faltan nutrientes, el resultado es `datos insuficientes`.

## Cómo instalarlo

1. En n8n, crea un workflow nuevo e **importa** el archivo `SnackCheck_workflow_final.json` (menú ⋯ → *Import from file*).
2. En **Credentials**, crea una credencial **Groq** con tu propia clave y nómbrala `Groq account`. Asigna esa credencial al nodo *Groq Chat Model*.
3. **Nunca subas la clave al repositorio.** El JSON exportado no debe contener claves; revísalo antes de hacer commit.

## Cómo ejecutarlo

> **Estado actual (honesto):** el webhook está **solo en modo de prueba** (URL `/webhook-test/...`). El workflow **no está publicado**.

**Modo prueba (lo que funciona hoy):**

1. Abre el workflow en n8n y pulsa **Execute workflow** (queda escuchando una sola llamada).
2. Envía el POST a la *Test URL* del nodo Webhook:

```bash
curl -X POST "<TU-URL-DEL-WEBHOOK>" \
  -H "Content-Type: application/json" \
  -d '{"barcode":"5449000000996"}'
```

3. La URL de prueba sirve para **una sola llamada** por cada vez que pulsas Execute workflow.

**Modo producción:** al **publicar** el workflow, el webhook usa la *Production URL* (`/webhook/...`) y responde siempre. Aún no se ha hecho.

## Ejemplo de resultado real

Petición: `{"barcode":"5449000000996"}` → HTTP 200

```json
{
  "producto": "Coca-Cola Original",
  "marca": "COCA-COLA SERVICES SA/NV",
  "azucar": 10.9,
  "sal": 0,
  "grasa": 0,
  "kcal": 44,
  "nivelAzucar": "medio",
  "nutriscore": "e",
  "altos": 0,
  "lecturaSemaforo": "saludable",
  "lecturaNutri": "no saludable",
  "veredicto": "no saludable",
  "mensaje": "Veredicto: no saludable. Esta Coca‑Cola Original contiene 10.9 g de azúcar por cada 100 g y tiene un Nutri‑Score e."
}
```

El semáforo daría "saludable" (azúcar 10.9 g, sal 0, grasa 0), pero el Nutri-Score **e** lo baja a "no saludable". Por eso el veredicto es el peor de los dos.

## Respuestas de error

| Caso | Código | Respuesta |
|---|---|---|
| Código inválido | 400 | `{"error":"Código de barras inválido"}` |
| Producto no encontrado | 404 | JSON de error del nodo `Respond - Producto No Encontrado` |

## Pruebas

Ver [`TEST_LOG.md`](TEST_LOG.md). Hay casos ejecutados y casos **pendientes**.

## Limitaciones

- Webhook solo en modo prueba; falta publicar el workflow.
- Los datos dependen de Open Food Facts: si faltan nutrientes, el resultado es `datos insuficientes`.
- Casos pendientes de probar: código no encontrado, código vacío y 15 dígitos (ver `TEST_LOG.md`).

## Archivos de esta entrega

| Archivo | Contenido |
|---|---|
| `README.md` | Este documento |
| `TEST_LOG.md` | Registro de pruebas |
| `CHANGELOG.md` | Historial de cambios |
| `diagrama_flujo.png` / `.mmd` | Diagrama del flujo (imagen y fuente) |
| `SnackCheck_workflow_final.json` | Workflow exportado de n8n |
