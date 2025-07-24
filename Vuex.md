# **Was ist ein State Management Pattern?**

- In einer kleinen Vue-App kannst du Daten (z.B. ob ein User eingeloggt ist, was im Warenkorb liegt) direkt in den Komponenten speichern und weitergeben.
- In einer **größeren App** (wie deinem Webshop) gibt es aber viele Komponenten, die auf die gleichen Daten zugreifen oder diese ändern wollen (z.B. Preise, User-Status, Warenkorb).
- Damit das **übersichtlich und kontrollierbar** bleibt, gibt es ein zentrales „Lager“ für alle wichtigen Daten: **den Store**.

---

## **Was ist Vuex?**

- **Vuex** ist eine Bibliothek für Vue.js, die dieses zentrale Datenlager (den „Store“) bereitstellt.
- **State** = Der aktuelle Stand aller wichtigen Daten (z.B. Produkte, Preise, User-Status).
- **Mutations** = Die einzige erlaubte Möglichkeit, den State zu verändern (quasi „offizielle Änderungsanträge“).
- **Actions** = Asynchrone Vorgänge (z.B. API-Anfragen), die am Ende Mutations auslösen.
- **Getters** = „Abfragen“ auf den State, um z.B. berechnete Werte zu bekommen.

---

## **Wie sieht das im Projekt aus?**

**Beispiel: Preisabfrage für ein Produkt**
1. **Komponente** (z.B. ProductDetail) will einen Preis anzeigen.
2. Sie „fordert“ den Preis beim Store an (`store.dispatch('prices/require', { sku, quantity })`).
3. **Action** im Store macht einen API-Call zu Spryker.
4. **Mutation** speichert das Ergebnis (Preis oder Fehler) im State.
5. **Getter** gibt den Preis (oder das Fehler-Flag) an die Komponente zurück.
6. **Komponente** zeigt Preis oder Hinweistext an – je nach State.

---

## **Warum ist das gut?**

- **Alle wichtigen Daten an einem Ort** → weniger Chaos, weniger Fehler.
- **Jede Komponente kann auf die gleichen Daten zugreifen** (z.B. Warenkorb, Preise, User-Status).
- **Änderungen sind nachvollziehbar** (über Mutations).
- **Einfach zu testen und zu debuggen**.

---

## **In deinem Projekt:**
- Du hast z.B. `store/prices.js` für Preise, `store/auth.js` für Login-Status usw.
- Komponenten fragen Daten beim Store an und reagieren auf Änderungen.
- Wenn Spryker einen Fehler zurückgibt (z.B. kein Preis für Gäste), speicherst du das im Store und die Komponente zeigt den passenden Text.

---

**Kurz gesagt:**  
Vuex ist wie ein zentrales Lager für alle wichtigen Daten deiner App.  
Alle Komponenten holen sich von dort, was sie brauchen, und melden Änderungen dorthin zurück.  
Das macht große Apps wie deinen Webshop übersichtlich und stabil.

[Vuex](https://v3.vuex.vuejs.org/#what-is-a-state-management-pattern)