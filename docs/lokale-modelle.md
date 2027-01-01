# Pitwall mit einem lokalen Modell verwenden

[English](local-models.en.md)

Öffne beim ersten Start den Schritt **KI-Anbindung**. Du kannst die Einrichtung später mit
`python3 setup/xlrte_setup.py` im Projektordner erneut aufrufen.

Wähle **einen** der beiden Wege. Die Bilder zeigen den echten Dialog mit simulierten Modelllisten.
Ersetze die erfundenen Modellnamen durch die Kennung auf deinem Rechner.

## Ollama

1. Starte Ollama mit einem bereits heruntergeladenen lokalen Chatmodell.
2. Wähle **Ollama** und lass die **Adresse** bei `http://127.0.0.1:11434`.
3. Klicke auf **Verbindung testen**. Übernimm den Namen einschließlich des Tags in **Modell**.
   Fehlt dein Modell in der Vorschau? Die vollständige [Modellliste](https://docs.ollama.com/api/tags)
   findest du im Browser unter `http://127.0.0.1:11434/api/tags` im Feld `name`.

![Ollama mit Adresse, Modell und Ergebnis des Verbindungstests](media/ollama-de.png)

## Lokaler OpenAI-kompatibler Server

1. Lade ein Chatmodell und starte den lokalen Server, z. B. in [LM Studio](https://lmstudio.ai/docs/developer/openai-compat).
2. Wähle **Lokaler Server, OpenAI-kompatibel**. Trage bei **Adresse** etwa
   `http://127.0.0.1:1234/v1` ein. Passe den Port an deinen Server an und lass `/v1` stehen.
3. Klicke auf **Verbindung testen**. Trage die genaue Modell-ID in **Modell** ein.
   Bei diesem Beispiel steht sie unter `http://127.0.0.1:1234/v1/models` im Feld `data[].id`.

![Lokaler Server mit der Basisadresse bis einschließlich /v1 im englischen Dialog](media/local-en.png)

## Prüfen und speichern

Der Test ruft die Modellliste ab und zeigt höchstens acht Namen. Auch bei einem Tippfehler im Feld
**Modell** kann er erfolgreich sein. Wenn der Chat scheitert, prüfe die ID und die Adresse.
Pitwall hängt selbst `/api/chat` bzw. `/chat/completions` an.

Klicke auf **Weiter** und aktiviere unter **Datenschutz** die Option **Nur lokal arbeiten**.
Sie sperrt entfernte Anbieter, prüft aber die eingegebene Adresse nicht. Nutze einen Server auf
`127.0.0.1`, der das Modell selbst ausführt und nichts weiterleitet. Kontrolliere unter **Prüfen**
das Modell und die Datenschutzeinstellung, dann klicke auf **Speichern**.
