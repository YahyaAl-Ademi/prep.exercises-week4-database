# Recipe Database: NoSQL Conversion Exercise

This document explains how to convert a **normalized SQL recipe database** into a **document-based MongoDB database**. It includes collections, embedding decisions, example queries, reasoning, and a database choice discussion.

---

## Collections

In MongoDB, I use **collections** instead of multiple normalized tables:

| SQL Table      | MongoDB Collection / Field | Notes |
|----------------|---------------------------|-------|
| `recipes`      | `recipes`                 | Main collection containing all recipe info. |
| `cuisines`     | Embedded in `recipes` as a field | Cuisine is a small, stable value. |
| `categories`   | Embedded in `recipes` as an array | Simple tags, no extra metadata. |
| `ingredients`  | Embedded in `recipes` as an array of objects | Specific to each recipe. |
| `instructions` | Embedded in `recipes` as an array of objects | Each recipe has unique steps. |

> I only need **one main collection: `recipes`**.

---

## Example Recipe Document

```json
{
  "recipes": [
    {
      "_id": 1,
      "name": "Vegan Sushi Rolls",
      "cuisine": "Japanese",
      "categories": ["Vegan", "Gluten-Free"],
      "ingredients": [
        { "name": "Sushi Rice", "quantity": 200, "unit": "grams" },
        { "name": "Nori Sheets", "quantity": 5, "unit": "pieces" },
        { "name": "Avocado", "quantity": 1, "unit": "piece" }
      ],
      "instructions": [
        { "step_number": 1, "text": "Cook the sushi rice.", "duration_minutes": 20 },
        { "step_number": 2, "text": "Spread rice on nori sheet.", "duration_minutes": 5 },
        { "step_number": 3, "text": "Add avocado slices and roll tightly.", "duration_minutes": 10 }
      ]
    },
    {
      "_id": 2,
      "name": "Mashed Potatoes",
      "cuisine": "American",
      "categories": ["Vegetarian", "Side Dish"],
      "ingredients": [
        { "name": "Potato", "quantity": 500, "unit": "grams" },
        { "name": "Butter", "quantity": 50, "unit": "grams" },
        { "name": "Salt", "quantity": 5, "unit": "grams" }
      ],
      "instructions": [
        { "step_number": 1, "text": "Boil potatoes until soft.", "duration_minutes": 20 },
        { "step_number": 2, "text": "Mash potatoes and add butter.", "duration_minutes": 10 },
        { "step_number": 3, "text": "Season with salt.", "duration_minutes": 2 }
      ]
    },
    {
      "_id": 3,
      "name": "No-Bake Chocolate Cake",
      "cuisine": "French",
      "categories": ["Cake", "Dessert"],
      "ingredients": [
        { "name": "Chocolate", "quantity": 200, "unit": "grams" },
        { "name": "Sugar", "quantity": 100, "unit": "grams" },
        { "name": "Cream", "quantity": 150, "unit": "ml" }
      ],
      "instructions": [
        { "step_number": 1, "text": "Mix chocolate and cream until smooth.", "duration_minutes": 10 },
        { "step_number": 2, "text": "Pour mixture into cake pan.", "duration_minutes": 5 },
        { "step_number": 3, "text": "Refrigerate until set.", "duration_minutes": 120 }
      ]
    }
  ]
}

```

---

## MongoDB Queries

**Vegetarian Recipes with Potatoes**

```js
db.recipes.find(
  { "ingredients.name": "Potato" },
   { name: 1, ingredients: 1, _id: 0 }
);
```

**Cakes That Do Not Require Baking**

```js
db.recipes.find(
  {
    categories: "Cake",
    "instructions.text": { $not: /bake/i }
  },
  { name: 1, _id: 0 }
);
```

**Vegan Japanese Recipes**

```js
db.recipes.find(
  {
    cuisine: "Japanese",
    categories: "Vegan"
  },
  { name: 1, cuisine: 1, _id: 0 }
);
```

---

## Embedding vs. Normalizing Decisions

| Data         | Approach       | Reason |
|--------------|----------------|--------|
| Ingredients  | Embedded array | Specific to each recipe; not reused. |
| Instructions | Embedded array | Each recipe has unique steps. |
| Categories   | Embedded array | Simple tags; no extra metadata. |
| Cuisine      | Embedded field | Small set of values; embedding is simpler. |

I embed most data to:

- Avoid complex joins (MongoDB has no native joins).  
- Optimize for reading entire recipes in one query.  
- Make schema flexible for future changes.

---

## Assumptions 

- Ingredients and instructions are unique per recipe.  
- Categories are simple labels, no extra details.  
- Cuisine values are small and stable.  
- Database is read-heavy; fetching full recipes is common.

---

## PostgreSQL vs. MongoDB 

| Feature        | PostgreSQL (SQL)                    | MongoDB (NoSQL)                       |
|----------------|------------------------------------|--------------------------------------|
| Schema         | Fixed, normalized schema           | Flexible, schema-less documents       |
| Relationships  | Strong with foreign keys/joins     | Manual linking or embedding           |
| Scaling        | Vertical scaling                   | Easy horizontal scaling               |
| Best For       | Transaction-heavy apps, strict data integrity | Flexible data, JSON-heavy apps, quick development |

## Choice 

If starting from scratch, MongoDB is preferred for this project because:

- Recipes are document-like objects.  
- Schema changes frequently; MongoDB handles it easily.  
- Queries often fetch entire recipes, ideal for document storage.  
- Fits modern API design where data is returned as JSON.  

> If strong data integrity or complex reporting was critical, PostgreSQL would be a better choice.

