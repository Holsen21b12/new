## 📋 LES 5 TABLES DE VOTRE BASE

### 1. **students** - Les Élèves 👨‍🎓
**Ce qu'elle contient :**
- Les identifiants de connexion des élèves
- Leurs noms complets
- Leur classe
- La date d'inscription

**À quoi ça sert :**
- Permet aux élèves de se connecter
- Identifie qui fait quel quiz
- Permet de suivre la progression de chaque élève

---

### 2. **teachers** - Les Enseignants 👨‍🏫
**Ce qu'elle contient :**
- Les identifiants des enseignants
- Leurs mots de passe (hashés)
- Leur rôle

**À quoi ça sert :**
- Permet aux enseignants de se connecter
- Donne accès aux fonctionnalités de gestion
- Distingue les droits d'accès

**Compte par défaut :** `admin / admin123`

---

### 3. **categories** - Les Catégories 📚
**Ce qu'elle contient :**
- Les noms des catégories de quiz
- Des icônes (emojis) pour les identifier

**À quoi ça sert :**
- Organise les questions par thème
- Permet aux élèves de choisir leur sujet
- Structure les quiz

**3 catégories par défaut :**
- 💻 Bureautique
- 🌐 Internet  
- 🧠 Logique Informatique

---

### 4. **questions** - Les Questions ❓
**Ce qu'elle contient :**
- Le texte des questions
- 4 options de réponse
- La bonne réponse
- Une explication (optionnelle)
- Un niveau de difficulté

**À quoi ça sert :**
- C'est le contenu des quiz
- Chaque question est liée à une catégorie
- Les élèves répondent à ces questions pendant les quiz

**9 questions par défaut** (3 par catégorie)

---

### 5. **results** - Les Résultats 📊
**Ce qu'elle contient :**
- Quel élève a fait un quiz
- Dans quelle catégorie
- Son score (nombre de bonnes réponses)
- Le nombre total de questions
- Le pourcentage de réussite
- La date et l'heure du quiz

**À quoi ça sert :**
- Suit la progression des élèves
- Calcule les statistiques
- Permet aux élèves de voir leurs performances
- Permet aux enseignants de suivre les progrès
