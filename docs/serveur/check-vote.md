---
id: check-vote
title: Vérifier le vote d'un joueur
sidebar_label: Vérification vote
description: Permet de vérifier si un joueur a voté dans les deux dernières heures.
---

# Vérifier le vote d'un joueur

## 🔹 Description
Cette requête permet de vérifier si un joueur de votre serveur a voté dans les **deux dernières heures**.  
Utile pour débloquer des récompenses ou appliquer des bonus.

---

## 🔹 Endpoint
```http
POST https://serveur-rank.fr/api/server/votes
```

---

## 🔹 Paramètres

### 🔸 Headers
| Nom        | Type   | Obligatoire | Description                    |
|------------|--------|-------------|--------------------------------|
| x-api-key  | string | ✅          | Clé API permettant l’accès.   |

### 🔸 Body
```json
{
  "username": "PseudoDuJoueur",
  "ip": "192.168.1.1"
}
```

| Nom      | Type   | Obligatoire | Description                              |
|----------|--------|-------------|------------------------------------------|
| username | string | ✅           | Pseudo du joueur Minecraft.             |
| ip       | string | ✅           | Adresse IP du joueur.                   |

---

## 🔹 Exemple de requête
```bash
curl -X POST "https://serveur-rank.fr/api/server/votes" -H "Content-Type: application/json" -H "x-api-key: VOTRE_CLE_API" -d '{
  "username": "Steve",
  "ip": "192.168.1.1"
}'
```

---

## 🔹 Exemple de réponse

### ✅ Succès
```json
{
  "status": "success",
  "data": {
    "username": "Steve",
    "at": "2025-10-02 00:10:00"
  }
}
```

### ❌ Joueur n’a pas voté
```json
{
  "status": "error",
  "message": "Aucun vote trouvé"
}
```

---

## 🔹 Codes de retour
| Code | Signification                                |
|------|----------------------------------------------|
| 200  | Succès de la vérification                    |
| 401  | Clé API manquante ou invalide                |
| 500  | Erreur interne du serveur                    |

---

## 🔹 Notes
- La vérification couvre uniquement les **2 dernières heures**.  
- Assurez-vous de transmettre à la fois le **pseudo** et l’**IP** pour éviter la fraude.  
- Pensez à gérer le cas `status: error` côté serveur pour ne pas accorder de récompense.  
