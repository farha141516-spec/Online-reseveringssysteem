markdown
# 📅 BookEasy - Reserveringssysteem

Een simpele website waarmee klanten online een afspraak kunnen maken en de eigenaar alle afspraken kan bekijken. Gemaakt als opdracht voor de opleiding **Software Developer**.

---

## 💡 Wat doet deze app?
* **Klanten** kunnen een account aanmaken, inloggen en een afspraak inplannen (bijvoorbeeld voor een knipbeurt).
* **De beheerder (admin)** kan alle afspraken bekijken, wijzigen en nieuwe diensten of prijzen toevoegen.
* **Het systeem** zorgt ervoor dat twee mensen niet tegelijk op dezelfde tijd kunnen boeken.

---

## 🛠️ Gebruikte technieken
*(Pas dit even aan naar wat jij gebruikt)*
* **Voorkant (Frontend):** HTML, CSS, JavaScript
* **Achterkant (Backend):** PHP
* **Database:** MySQL

---

## 🗄️ Database
De database bestaat uit 3 tabellen:
1. **`users`** – Slaat de gegevens van klanten en de admin op.
2. **`services`** – Slaat de diensten, prijzen en tijdsduur op.
3. **`appointments`** – Slaat alle gemaakte afspraken op.

---

## 🚀 Hoe start je het project op?
1. Download deze code (of gebruik `git clone`).
2. Zet de map in je lokale server (bijvoorbeeld `htdocs` in XAMPP).
3. Open **phpMyAdmin** en maak een nieuwe database aan met de naam `bookeasy`.
4. Importeer het bestand `database.sql` in deze database.
5. Open je browser en ga naar `http://localhost/bookeasy`.

---

## 👤 Gemaakt door
* **[Jouw Naam]**