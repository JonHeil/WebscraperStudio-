<script setup>
import { computed, ref } from 'vue'

const targetUrl = ref('')
const canPreview = computed(() => targetUrl.value.trim().length > 0)
</script>

<template>
  <div class="page">
    <header class="hero">
      <div class="hero-content">
        <div>
          <p class="pretitle">Dein erstes Vue-Projekt</p>
          <h1>Webscraper Studio</h1>
          <p class="lead">
            Gestalte deinen Desktop-Workflow für das Analysieren von Websites. Die folgenden
            Arbeitsblöcke helfen dir, jeden Schritt strukturiert aufzubauen, bevor du Funktionen
            implementierst.
          </p>
        </div>

        <div class="hero-summary">
          <h2>Aktuelle Aufgabe</h2>
          <p>
            Definiere den Ablauf deiner Scraper-Planung. Die Karten unten lassen sich öffnen und
            liefern dir Kontext sowie Platz für Notizen, wenn du die Logik später ergänzen möchtest.
          </p>
        </div>
      </div>
    </header>

    <main class="workspace">
      <section class="plan-overview">
        <h2 class="section-title">Arbeitsbereiche</h2>
        <p class="section-subtitle">
          Jeder Block fasst einen Teil deines Scraper-Workflows zusammen. Öffne die Bereiche, um die
          Aufgaben und Anforderungen zu dokumentieren.
        </p>

        <div class="task-grid">
          <details class="task-card" open>
            <summary>
              <span class="task-title">Zielseite analysieren</span>
              <span class="task-meta">Start hier</span>
            </summary>
            <div class="task-body analysis-body">
              <div class="task-copy">
                <p>
                  Sammle alle Informationen über die Website, die du bearbeiten möchtest. Je genauer
                  deine Analyse ist, desto leichter fällt später die Umsetzung.
                </p>
                <ul>
                  <li>Beispiel-URLs auflisten und Besonderheiten notieren</li>
                  <li>HTML-Strukturen mit Selektoren oder XPath dokumentieren</li>
                  <li>Seitentyp (statisch, SPA, infinite scroll) markieren</li>
                </ul>
              </div>

              <div class="analysis-workbench">
                <form class="analysis-form" @submit.prevent>
                  <label class="form-label" for="target-url">
                    URL für die Analyse
                    <span class="form-hint">Gib die Seite ein, die du später scrapen möchtest.</span>
                  </label>
                  <div class="input-row">
                    <input
                      id="target-url"
                      v-model="targetUrl"
                      type="url"
                      placeholder="https://www.example.com"
                      autocomplete="off"
                      spellcheck="false"
                    />
                    <button type="button" class="preview-btn" :disabled="!canPreview">
                      Vorschau abrufen&nbsp;(geplant)
                    </button>
                  </div>
                  <p class="info-note">
                    Die Vorschau wird später durch einen Backend-Service erzeugt, der die Seite via
                    Headless-Browser lädt und mit Beautiful Soup analysiert.
                  </p>
                </form>

                <div class="preview-panels">
                  <section class="preview-card">
                    <header>
                      <h3>Screenshot</h3>
                      <span class="badge">PNG</span>
                    </header>
                    <div
                      class="preview-placeholder"
                      :class="{ 'preview-placeholder--active': canPreview }"
                    >
                      <p v-if="canPreview">
                        Hier wird ein gerenderter Screenshot der Seite erscheinen. Solange die
                        Backend-Funktion noch fehlt, dient dieser Bereich als Platzhalter.
                      </p>
                      <p v-else>
                        Gib eine URL ein, um später einen Screenshot zu erzeugen, sobald die
                        Funktion implementiert ist.
                      </p>
                    </div>
                  </section>

                  <section class="preview-card">
                    <header>
                      <h3>HTML-Struktur</h3>
                      <span class="badge">DOM</span>
                    </header>
                    <div
                      class="preview-placeholder"
                      :class="{ 'preview-placeholder--active': canPreview }"
                    >
                      <p v-if="canPreview">
                        Hier siehst du künftig eine formatierte DOM-Ansicht (z. B. Ausschnitt aus
                        Beautiful Soup), um relevante Selektoren einfacher zu finden.
                      </p>
                      <p v-else>
                        Sobald du eine URL hinterlegst und wir die Analyse implementiert haben,
                        werden hier Strukturen und Attribute der Seite angezeigt.
                      </p>
                    </div>
                  </section>
                </div>
              </div>
            </div>
          </details>

          <details class="task-card">
            <summary>
              <span class="task-title">Anfrage & Zugriff planen</span>
              <span class="task-meta">Technische Vorbereitung</span>
            </summary>
            <div class="task-body">
              <p>
                Lege fest, wie der Scraper später auf die Daten zugreift. Hier kannst du Tools,
                Bibliotheken und mögliche Sicherheitsmechanismen festhalten.
              </p>
              <ul>
                <li>HTTP-Client, Request-Taktung und Header definieren</li>
                <li>Robots.txt, Captchas und Authentifizierung prüfen</li>
                <li>Fehler- und Retry-Strategien grob skizzieren</li>
              </ul>
            </div>
          </details>

          <details class="task-card">
            <summary>
              <span class="task-title">Daten extrahieren</span>
              <span class="task-meta">Parsing-Schicht</span>
            </summary>
            <div class="task-body">
              <p>
                Beschreibe, wie du später einzelne Datenpunkte herausziehst. Nutze diesen Bereich,
                um Felder zu definieren und mögliche Transformationen zu notieren.
              </p>
              <ul>
                <li>Benötigte Felder (z. B. Titel, Preis, Datum) sammeln</li>
                <li>Parsing-Strategie (CSS-Selektor, XPath, Regex) festlegen</li>
                <li>Validierungen und Bereinigungen (Trim, Normalisierung) planen</li>
              </ul>
            </div>
          </details>

          <details class="task-card">
            <summary>
              <span class="task-title">Ergebnisse speichern & prüfen</span>
              <span class="task-meta">Output vorbereiten</span>
            </summary>
            <div class="task-body">
              <p>
                Überlege dir, wie du Ergebnisse festhältst und später überprüfst. So kannst du Tests
                und Beobachtung früh einplanen.
              </p>
              <ul>
                <li>Zielformat wählen (JSON, CSV, Datenbank, API)</li>
                <li>Qualitätskriterien und Erfolgsmetriken auflisten</li>
                <li>Monitoring-Ideen (Logs, Alerts, Dashboards) sammeln</li>
              </ul>
            </div>
          </details>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  padding: 3.5rem clamp(2rem, 6vw, 7rem) 5rem;
  width: 100%;
  max-width: none;
  margin: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #1f2933;
  background: linear-gradient(180deg, #f8fafc 0%, #f1f5f9 100%);
}

.hero {
  margin-bottom: 3rem;
}

.pretitle {
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #3f7cac;
  font-weight: 600;
  margin-bottom: 0.75rem;
}

h1 {
  font-size: clamp(2.2rem, 5vw, 3.2rem);
  margin-bottom: 1rem;
  color: #1a365d;
}

.lead {
  font-size: 1.1rem;
  max-width: 640px;
  color: #334155;
}

.hero-content {
  display: grid;
  gap: 2.5rem;
  align-items: start;
}

.hero-summary {
  background: linear-gradient(135deg, rgba(59, 130, 246, 0.22), rgba(59, 130, 246, 0.08));
  border-radius: 1.5rem;
  padding: 1.75rem 2rem;
  border: 1px solid rgba(59, 130, 246, 0.25);
  box-shadow: 0 14px 35px rgba(15, 23, 42, 0.12);
}

.hero-summary h2 {
  font-size: 1.3rem;
  margin-bottom: 0.75rem;
  color: #0f172a;
}

.hero-summary p {
  margin: 0;
  color: #1f2937;
}

.workspace {
  display: flex;
  flex-direction: column;
  gap: 3rem;
}

.plan-overview {
  background: #ffffff;
  border-radius: 1.5rem;
  padding: 2.75rem 2.5rem;
  box-shadow: 0 24px 60px rgba(15, 23, 42, 0.12);
  border: 1px solid rgba(15, 23, 42, 0.04);
}

.section-title {
  font-size: 1.7rem;
  margin-bottom: 0.75rem;
  color: #0f172a;
}

.section-subtitle {
  color: #475569;
  margin-bottom: 2rem;
  max-width: 820px;
}

.task-grid {
  display: grid;
  gap: 2.25rem;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
}

.task-card {
  background: linear-gradient(180deg, rgba(248, 250, 252, 0.95), rgba(241, 245, 249, 0.85));
  border-radius: 1.25rem;
  border: 1px solid rgba(148, 163, 184, 0.35);
  box-shadow: 0 18px 45px rgba(15, 23, 42, 0.08);
  padding: 0;
  overflow: hidden;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.task-card[open] {
  transform: translateY(-4px);
  box-shadow: 0 24px 55px rgba(15, 23, 42, 0.12);
}

.task-card summary {
  cursor: pointer;
  list-style: none;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 1.6rem 1.8rem;
  background: rgba(59, 130, 246, 0.12);
  border-bottom: 1px solid rgba(59, 130, 246, 0.25);
  font-weight: 600;
  color: #0f172a;
}

.task-card summary::-webkit-details-marker {
  display: none;
}

.task-card summary::after {
  content: '⌄';
  font-size: 1.4rem;
  color: #1d4ed8;
  transition: transform 0.2s ease;
}

.task-card[open] summary::after {
  transform: rotate(-180deg);
}

.task-title {
  font-size: 1.1rem;
}

.task-meta {
  font-size: 0.85rem;
  color: #2563eb;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.task-body {
  padding: 1.6rem 1.8rem 2.2rem;
  display: grid;
  gap: 1rem;
  color: #1f2937;
}

.task-body ul {
  margin: 0;
  padding-left: 1.25rem;
  display: grid;
  gap: 0.4rem;
}

.analysis-body {
  gap: 2.25rem;
}

.analysis-workbench {
  display: grid;
  gap: 1.75rem;
  grid-template-columns: minmax(0, 1.1fr) minmax(0, 1.6fr);
  align-items: start;
}

.analysis-form {
  display: grid;
  gap: 1rem;
  padding: 1.4rem;
  border-radius: 1rem;
  background: #f8fafc;
  border: 1px dashed rgba(59, 130, 246, 0.4);
}

.form-label {
  font-weight: 600;
  display: grid;
  gap: 0.4rem;
  color: #0f172a;
}

.form-hint {
  font-weight: 400;
  font-size: 0.9rem;
  color: #475569;
}

.input-row {
  display: grid;
  gap: 0.75rem;
  grid-template-columns: minmax(0, 1fr) auto;
}

.input-row input {
  background: #ffffff;
  border: 1px solid rgba(148, 163, 184, 0.6);
  border-radius: 0.75rem;
  padding: 0.85rem 1rem;
  font-size: 0.95rem;
  color: #0f172a;
  transition: border 0.2s ease, box-shadow 0.2s ease;
}

.input-row input:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.18);
}

.preview-btn {
  padding: 0.75rem 1.2rem;
  border-radius: 0.75rem;
  border: none;
  background: linear-gradient(135deg, #2563eb, #1d4ed8);
  color: #ffffff;
  font-weight: 600;
  font-size: 0.9rem;
  cursor: not-allowed;
  opacity: 0.8;
}

.preview-btn:disabled {
  background: linear-gradient(135deg, rgba(37, 99, 235, 0.5), rgba(29, 78, 216, 0.5));
}

.info-note {
  margin: 0;
  font-size: 0.85rem;
  color: #475569;
}

.preview-panels {
  display: grid;
  gap: 1.4rem;
}

.preview-card {
  background: #ffffff;
  border-radius: 1rem;
  border: 1px solid rgba(148, 163, 184, 0.35);
  padding: 1.2rem 1.4rem;
  display: grid;
  gap: 0.8rem;
}

.preview-card header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #0f172a;
}

.preview-card h3 {
  margin: 0;
  font-size: 1.05rem;
}

.badge {
  font-size: 0.75rem;
  padding: 0.3rem 0.55rem;
  border-radius: 999px;
  background: rgba(37, 99, 235, 0.15);
  color: #1d4ed8;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.preview-placeholder {
  min-height: 160px;
  border-radius: 0.9rem;
  border: 1px dashed rgba(37, 99, 235, 0.35);
  background: repeating-linear-gradient(
    135deg,
    rgba(59, 130, 246, 0.08),
    rgba(59, 130, 246, 0.08) 12px,
    rgba(191, 219, 254, 0.18) 12px,
    rgba(191, 219, 254, 0.18) 24px
  );
  padding: 1.1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: #475569;
  transition: border 0.2s ease, background 0.2s ease;
}

.preview-placeholder--active {
  border-color: rgba(37, 99, 235, 0.65);
  background: #f0f9ff;
  color: #1f2937;
}

@media (min-width: 1080px) {
  .hero-content {
    grid-template-columns: minmax(0, 2fr) minmax(0, 1.1fr);
  }

  .lead {
    font-size: 1.15rem;
  }
}

@media (max-width: 720px) {
  .page {
    padding: 2.5rem 1.5rem 4rem;
  }

  .task-card summary {
    flex-direction: column;
    align-items: flex-start;
  }

  .task-meta {
    letter-spacing: 0.05em;
  }

  .analysis-workbench {
    grid-template-columns: 1fr;
  }

  .input-row {
    grid-template-columns: 1fr;
  }

  .preview-btn {
    width: 100%;
  }
}
</style>
