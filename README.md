# Tessilgommapneumatici.it

Un sito web moderno per la vendita di pneumatici e prodotti in gomma, costruito con Next.js 14 e TypeScript.

## 🚀 Caratteristiche

- **Design Responsive**: Ottimizzato per desktop, tablet e mobile
- **Carrello Funzionale**: Sistema completo di gestione carrello con localStorage
- **Catalogo Prodotti**: Visualizzazione prodotti con filtri per categoria
- **Interfaccia Italiana**: Completamente localizzata in italiano
- **Performance Ottimizzate**: Utilizzo di Next.js 14 con App Router
- **TypeScript**: Tipizzazione completa per maggiore sicurezza
- **Tailwind CSS**: Styling moderno e responsive

## 📦 Tecnologie Utilizzate

- **Next.js 14** - Framework React con App Router
- **TypeScript** - Tipizzazione statica
- **Tailwind CSS** - Framework CSS utility-first
- **React Context** - Gestione stato globale per il carrello
- **React Hooks** - Gestione stato locale

## 🏗️ Struttura del Progetto

```
src/
├── app/                    # App Router di Next.js
│   ├── about/             # Pagina Chi Siamo
│   ├── cart/              # Pagina Carrello
│   ├── contact/           # Pagina Contatti
│   ├── products/          # Pagina Prodotti
│   ├── globals.css        # Stili globali
│   ├── layout.tsx         # Layout principale
│   └── page.tsx           # Homepage
├── components/            # Componenti React riutilizzabili
│   ├── BestSellers.tsx    # Sezione bestseller
│   ├── Footer.tsx         # Footer del sito
│   ├── Header.tsx         # Header con navigazione
│   ├── HeroSection.tsx    # Sezione hero
│   ├── OptimizedFeatures.tsx # Sezione caratteristiche
│   ├── PlaceholderImage.tsx   # Componente per immagini
│   └── ProductCategories.tsx  # Categorie prodotti
├── contexts/              # Context providers
│   └── CartContext.tsx    # Context per il carrello
└── lib/                   # Utilities e dati
    ├── data.ts           # Dati mock per prodotti
    └── types.ts          # Definizioni TypeScript
```

## 🛠️ Installazione e Avvio

1. **Installa le dipendenze:**
   ```bash
   npm install
   ```

2. **Avvia il server di sviluppo:**
   ```bash
   npm run dev
   ```

3. **Apri il browser su:**
   ```
   http://localhost:3000
   ```

## 📱 Pagine Disponibili

- **Homepage** (`/`) - Pagina principale con hero, categorie e bestseller
- **Prodotti** (`/products`) - Catalogo completo con filtri
- **Carrello** (`/cart`) - Gestione carrello acquisti
- **Chi Siamo** (`/about`) - Informazioni aziendali
- **Contatti** (`/contact`) - Form contatti e informazioni

## 🛒 Funzionalità Carrello

- Aggiunta/rimozione prodotti
- Modifica quantità
- Calcolo automatico totali (IVA, spedizione)
- Spedizione gratuita sopra €150
- Persistenza dati con localStorage

## 🎨 Personalizzazione

Il sito utilizza Tailwind CSS per lo styling. I colori principali possono essere modificati nel file `tailwind.config.ts`.

## 📈 Performance

- Lazy loading delle immagini
- Componenti ottimizzati
- Bundle splitting automatico di Next.js
- Immagini placeholder per fallback

## 🔧 Build per Produzione

```bash
npm run build
npm start
```

## 📄 Licenza

Questo progetto è proprietario di Tessilgommapneumatici.it

---

Sviluppato con ❤️ per Tessilgommapneumatici.it