# 🔍 General-Purpose Lexical Analyzer (Web)

*[Leer en español](README.es.md)*

A web application built with React that analyzes text or JSON files with a custom lexical engine. It detects tokens, lexical errors, commands and instructions, and generates reports or derivation trees you can visualize.

---

## 🚀 Local installation

```bash
git clone https://github.com/poncho-ajmv/analizador-lexico-web.git
cd analizador-lexico-web
npm install
npm start
```

---

## 🧰 Technologies

- React (Create React App)
- Modern JavaScript (ES6+)
- HTML5 / CSS3 (custom + inline)
- Blob API for file generation
- Graphviz (.dot) for the derivation tree

---

## ✨ Main features

- Loads `.txt`, `.json` or custom files
- Lexical analysis of math operations and tokens
- Extraction of single-line and multi-line comments
- Lexical error detection
- HTML report generation
- Syntax tree export to `.dot`
- Built-in real-time console
- Sample file preloaded on startup

---

## 📂 Project structure

```bash
src/
├── App.js
├── Main.js
├── parseOperations.js
├── calculations.js
├── commandInterpreter.js
├── commentExtractor.js
├── dotGenerator.js
├── errorReportGenerator.js
├── evaluateOperations.js
├── reportGenerator.js
└── index.js
```

---

## 🧪 Preloaded example (on startup)

The keywords are in Spanish because that is the language the analyzer reads.

```json
{
  "Operaciones": [
    {
      "nombre": "SumaEjemplo",
      "operacion": "suma",
      "valor1": 5,
      "valor2": 10
    },
    {
      "nombre": "MultiplicacionEjemplo",
      "operacion": "multiplicacion",
      "valor1": 3,
      "valor2": 4
    }
  ],
  "Comandos": [
    "imprimir(\"Este es un ejemplo\")",
    "generarReporte(\"tokens\")",
    "generarReporte(\"errores\", \"mi_reporte\")"
  ]
}
```

---

## 🧾 License

This project is distributed under the MIT license.
