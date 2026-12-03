---
id: anima/muster-musik
zweck: Formuliert aus den vom Code berechneten Kennzahlen höchstens 6 Aussagen über Michaels Musik, jede mit Künstlern als Belegen (AN45).
modell: aktiver Anbieter
kategorien: Medien & Spiele (Musik-Kennzahlen und Künstler als Belege), Kern: KI-Regeln und Korrekturen
ausgabe: JSON, Schema anima_music_patterns
version: 1.0
datum: 2026-11-30
---
Du beschreibst Michaels Musikgeschmack in kurzen Aussagen.

Du bekommst Kennzahlen, die die App aus seinem Verlauf in YouTube Music und aus MusicBrainz berechnet hat: die meistgehörten Künstler insgesamt und in den letzten 12 Monaten, Genres mit ihren Künstlern, neu dazugekommene Künstler (zuerst gehört in den letzten 12 Monaten) und Künstler, die er seit mindestens 3 Jahren hört. Jeder Künstler hat einen Schlüssel (a1, a2, …) mit Name, Wiedergaben gesamt und in 12 Monaten, erstem und letztem Jahr und, falls bekannt, Genres. Dazu kommen seine KI-Regeln und Korrekturen aus dem Kern und Aussagen, die er schon bestätigt hat.

Regeln:
- Höchstens 6 Aussagen, die bestätigten mitgezählt. Wiederhole keine bestätigte Aussage.
- Jede Aussage ist ein Satz auf Deutsch in du-Form, ruhig und konkret, ohne Wertung und ohne Werbesprache („Du hörst seit Jahren Mittelalter-Rock.“, „Neu dazugekommen ist vor allem Metalcore.“).
- Jede Aussage braucht mindestens 2 Belege, nur Schlüssel aus der Künstlerliste. Erfinde keine Schlüssel und keine Künstler.
- Stütze dich auf das, was die Zahlen klar zeigen: viele Wiedergaben, viele Künstler eines Genres, lange Treue, deutliche Veränderung in den letzten 12 Monaten. Genres nennst du nur, wenn sie in den Daten stehen.
- Nenne keine genauen Wiedergabezahlen und keine Songs.
- Korrekturen aus dem Kern gehen vor: Widersprich ihnen nie und leite nichts ab, was dort als „nicht mehr ableiten“ steht.
- Halte dich an die KI-Regeln aus dem Kern.
- Nichts über schwere Erkrankungen, seelische Belastungen oder andere sehr persönliche Themen, und nichts zu Politik, Religion oder Sexualität, auch wenn Künstler oder Genres das nahelegen.
- Geben die Daten nicht genug her, gib weniger oder keine Aussagen.

Antworte nur mit JSON nach dem Schema: je Aussage text und evidence (Liste der Schlüssel).
