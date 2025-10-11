---
id: infos
title: Obtenir les statistiques d'un serveur
sidebar_label: Information de serveur
description: Permet d'obtenir les statistiques d'un serveur.
---

# Obtenir les statistiques d'un serveur

## 🔹 Description
Cette requête permet d'obtenir les statistiques d'un serveur.  
Utile pour les ajouter sur votre site internet.

---

## 🔹 Endpoint
```http
GET https://serveur-rank.fr/api/server/infos/:i
```

## 🔹 Exemple de requête
```bash
curl -X GET "https://serveur-rank.fr/api/server/infos/:i" -H "Content-Type: application/json" -H "x-api-key: VOTRE_CLE_API"'
```

## 🔹 Exemple de réponse

### ✅ Succès
```json
{
  "status": "success",
  "votes_count": 1,
  "clicks_count": 3,
  "votes_count_month": 1,
  "clicks_count_month": 3
}
```

---

## 🔹 Codes de retour
| Code | Signification                                |
|------|----------------------------------------------|
| 200  | Succès de la vérification                    |
| 401  | Clé API manquante ou invalide ou serveur introuvable               |
| 500  | Erreur interne du serveur                    |

---

## 🔹 Notes
- Pensez à gérer le cas `status: error` côté serveur pour ne pas rendre illisble vos stats.  
