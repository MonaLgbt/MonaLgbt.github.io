---
title: Test 70
layout: default
protected: true
---

[Zurück zu index.md](../index.md)

# Vergleich der Windows-Editoren

Windows Notepad vs. M365 Markdown-Editor (in OneDrive und SharePoint)

<table>
  <thead>
    <tr>
      <th style="width: 50%;">Funktion</th>
      <th style="width: 25%;">Notepad</th>
      <th style="width: 25%;">M365-Dingsi</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Überschriften: <code>#, ##, ###</code></td>
      <td>✅</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Fett: <code>**Text**</code></td>
      <td>✅</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Kursiv: <code>*Text*</code></td>
      <td>✅</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Durchgestrichen: <code>~~Text~~</code></td>
      <td>✅</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Aufzählungen: <code>- Pt.</code></td>
      <td>✅</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Verschachtelte Listen: <br><code>→ - Pt.</code></td>
      <td>✅</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Nummerierte Listen: <code>1. Pt.</code></td>
      <td>✅</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Links: <code>[Text](Link)</code></td>
      <td>✅</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Bilder: <code>![Text](Link)</code></td>
      <td>❌</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Kommentar: <code>&gt; Text</code><br>Antwort: <code>&gt;&gt; Text</code></td>
      <td>❌</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Tabellen: <code>|:---:|</code></td>
      <td>❌</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Codeblöcke: <code>```Code```</code></td>
      <td>❌</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Inline-Code: <code>`Code`</code></td>
      <td>❌</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Checklisten: <code>- [x], - [ ]</code></td>
      <td>❌</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Horizontale Linien: <code>---</code></td>
      <td>❌</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Fußnote im Text: <code>[^1]</code><br>Fußnote unten: <code>[^1]: Text</code></td>
      <td>❌</td>
      <td>✅ ?</td>
    </tr>
    <tr>
      <td>GitHub-Flavored Markdown:</td>
      <td>❌</td>
      <td>✅ größtenteils</td>
    </tr>
    <tr>
      <td>Markdown-Quelltext:</td>
      <td>✅</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Gerenderte Vorschau:</td>
      <td>✅ einfach</td>
      <td>✅ umfangreich</td>
    </tr>
  </tbody>
</table>

## Kurzfassung

### Notepad

Kann im Wesentlichen nur:

- Überschriften
- Fett
- Kursiv
- Durchgestrichen
- Listen
- Links

Alles darüber hinaus (Tabellen, Codeblöcke, Checklisten, Bilder usw.) wird meist als normaler Text angezeigt.

### M365 Markdown-Editor

Kann zusätzlich:

- Tabellen
- Codeblöcke
- Inline-Code
- Blockzitate
- Checklisten
- Bilder
- Trennlinien
- große Teile von GitHub-Flavored Markdown

## Merksatz

Der **Notepad-Markdown-Support** ist eher ein Rich-Text-Formatierer mit Markdown-Syntax.

Das **M365-Dingsi** ist dagegen ein echter Markdown-Viewer/-Editor für Dokumentation und README-Dateien. Allerdings ohne die Möglichkeit mit Html, Css und JavaScript zu erweitern.

[weiter](075_Nerdistan.md)
