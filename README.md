# 🏋️ Fitness Routines API

API própria para o projeto de saúde e bem-estar. Cobre exercícios aeróbicos, lutas, yoga, HIIT e cálculo de gasto calórico + hidratação.

> Academia é coberta pela **ExerciseDB** (integração do Richard).

---

## 🚀 Instalação

```bash
npm install
cp .env.example .env
npm run dev     # desenvolvimento (nodemon)
npm start       # produção
```

---

## 📡 Endpoints

### `GET /exercises`
Lista todos os exercícios. Filtros opcionais por query string.

**Query params:**
- `category` — `corrida_caminhada`, `ciclismo`, `natacao`, `lutas`, `yoga_alongamento`, `hiit_funcional`
- `intensity` — `muito_baixa`, `baixa`, `moderada`, `alta`, `muito_alta`

```
GET /exercises?category=lutas&intensity=alta
```

---

### `GET /exercises/categories`
Retorna todas as categorias disponíveis.

---

### `GET /exercises/:id`
Detalhes de um exercício específico.

```
GET /exercises/martial_01
```

---

### `POST /calories/calculate`
Calcula calorias gastas com base em um exercício cadastrado.

**Body:**
```json
{
  "exercise_id": "cycling_02",
  "weight_kg": 75,
  "duration_min": 30,
  "distance_km": 10
}
```

**Resposta:**
```json
{
  "exercise": { "name": "Ciclismo moderado", "met": 8.0, ... },
  "results": {
    "calories_burned": 300,
    "hydration": { "recommended_ml": 250, "recommended_glasses": 1 },
    "avg_speed_kmh": 20.0
  }
}
```

---

### `POST /calories/custom`
Cálculo com MET manual (para atividades fora da lista).

**Body:**
```json
{
  "met": 6.5,
  "weight_kg": 70,
  "duration_min": 45,
  "activity_name": "Dança",
  "intensity": "moderada"
}
```

---

### `POST /routines/summary`
Recebe uma rotina completa e retorna o resumo total (calorias + hidratação).

**Body:**
```json
{
  "weight_kg": 75,
  "routine": [
    { "exercise_id": "run_walk_03", "duration_min": 30, "distance_km": 4 },
    { "exercise_id": "hiit_01", "duration_min": 20 }
  ]
}
```

**Resposta:**
```json
{
  "summary": {
    "total_calories_burned": 650,
    "total_duration_min": 50,
    "total_hydration": { "recommended_ml": 625, "recommended_glasses": 3 },
    "exercise_count": 2
  },
  "exercises": [ ... ]
}
```

---

### `GET /routines/suggestions`
Sugere exercícios para montar uma rotina.

```
GET /routines/suggestions?category=hiit_funcional&intensity=alta&limit=3
```

---

### `POST /hydration/calculate`
Calcula hidratação standalone (sem precisar de exercise_id).
Útil para integrar com ExerciseDB.

**Body:**
```json
{
  "duration_min": 60,
  "intensity": "alta",
  "weight_kg": 80
}
```

---

## 🧮 Sobre o cálculo de calorias

Utiliza a fórmula MET padrão da literatura científica:

> **Calorias = MET × peso_kg × tempo_horas**

Os valores MET são baseados no *Compendium of Physical Activities* (Ainsworth et al., 2011).

A hidratação segue as diretrizes da **ACSM (American College of Sports Medicine)**.

---

## 📁 Estrutura

```
fitness-api/
├── src/
│   ├── server.js
│   ├── routes/
│   │   ├── exercises.js
│   │   ├── calories.js
│   │   ├── routines.js
│   │   └── hydration.js
│   ├── controllers/
│   │   ├── exercisesController.js
│   │   ├── caloriesController.js
│   │   ├── routinesController.js
│   │   └── hydrationController.js
│   ├── data/
│   │   └── exercises.js
│   ├── middleware/
│   │   └── validate.js
│   └── utils/
│       └── calculator.js
├── .env.example
├── .gitignore
└── package.json
```
