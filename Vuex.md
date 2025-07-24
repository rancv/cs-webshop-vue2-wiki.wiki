# **Was ist ein State Management Pattern?**

In kleinen Vue-Apps kann ich Daten wie den Login-Status oder den Warenkorb direkt in den Komponenten speichern und weitergeben.

In größeren Apps – wie bei uns im Webshop – greifen viele Komponenten auf die gleichen Daten zu (z. B. Preise, User-Status, Warenkorb). Damit das übersichtlich und kontrollierbar bleibt, nutze ich ein zentrales Datenlager: den **Store**.

---

## **Was ist Vuex?**

**Vuex** ist eine Bibliothek für Vue.js, die so einen zentralen **Store** zur Verfügung stellt.
Darin arbeite ich mit:

* **State**: Hier liegen alle wichtigen Daten – z. B. Produkte, Preise, Login-Status.
* **Mutations**: Die einzige erlaubte Methode, um den State zu verändern.
* **Actions**: Für asynchrone Aufgaben wie API-Aufrufe – am Ende lösen sie Mutations aus.
* **Getters**: Um aus dem State berechnete oder gefilterte Daten zu bekommen.

---

## **Wie läuft das bei uns im Projekt ab?**

### Beispiel: Preisabfrage für ein Produkt

1. Eine Komponente wie `ProductDetail` will einen Preis anzeigen.
2. Sie fragt den Store mit `dispatch`:

   ```js
   this.$store.dispatch('prices/require', { sku, quantity });
   ```
3. Die **Action** im Store startet einen API-Aufruf zu Spryker.
4. Die **Mutation** speichert den erhaltenen Preis oder ein Fehler-Flag im **State**.
5. Die Komponente liest den Wert über einen **computed Getter** und zeigt Preis oder Hinweistext an.

---

## **Warum ist das hilfreich?**

* Ich habe **alle wichtigen Daten an einem Ort**, statt verteilt über viele Komponenten.
* Komponenten greifen **einheitlich** auf Daten zu – das reduziert Fehler.
* Ich kann Änderungen **nachvollziehen** und den Code **leichter testen und debuggen**.

---

## **So ist das bei uns umgesetzt**

* Es gibt z. B. `store/prices.js` für Preise, `store/auth.js` für Login-Status usw.
* Die Komponenten fordern Daten vom Store an – dieser kümmert sich um API-Aufrufe und speichert alles im State.
* Wenn Spryker einen Fehler meldet (z. B. Preis nicht für Gäste), speichern wir das im Store und zeigen in der Komponente einen passenden Text.

---

## **Konkret: Preis für ein Produkt anzeigen**

### 1. Die Komponente fordert einen Preis an

```js
this.$store.dispatch('prices/require', { sku: '12345', quantity: 1 });
```

### 2. Die Action im Store macht den API-Call

```js
require({ state, commit }, val) {
  commit(mutationTypes.REQUIRE_PRICE, val);
  loadPrices({ api: this.$api, state, commit, log: this.$log });
}
```

### 3. Die Mutation speichert das Ergebnis im State

```js
[mutationTypes.PROVIDE_PRICE](state, val) {
  // Speichert Preis oder Fehler-Flag im State
}
```

### 4. Die Komponente zeigt den Wert

```vue
<div v-if="price.guestPriceNotAvailable">
  Preise sind nur für eingeloggte Nutzer sichtbar.
</div>
<div v-else>
  {{ price.value }}
</div>
```

```js
computed: {
  price() {
    return this.$store.state.prices.prices['12345'][1];
  }
}
```

---

## **Meine Vorteile mit Vuex**

* Ich habe **zentrale, aktuelle Daten** – kein Durcheinander mit lokalen Kopien.
* Ich kann **Fehler einheitlich behandeln**, z. B. wenn ein Preis nicht verfügbar ist.
* Ich schreibe **weniger doppelte Logik** – einmal im Store gepflegt, überall nutzbar.

---

### **Fazit:**

Mit Vuex weiß jede Komponente zuverlässig, was gerade Sache ist – z. B. beim Preis eines Produkts. Ich muss die Logik nicht mehrfach bauen, sondern habe alles sauber im Store organisiert.

---

Wenn du magst, kann ich dir auch noch ein Diagramm oder eine einfache Zeichnung machen, wie Daten durch Vuex fließen.
