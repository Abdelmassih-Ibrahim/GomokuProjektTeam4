# Gomoku · från spelregel till testfall

Vad händer om en spelare försöker lägga en sten där det redan ligger en? Spelet ska avvisa draget, behålla samma stenar på brädet och låta samma spelare försöka igen. [TC-03 visar hur vi kontrollerar alla tre villkoren](Docs-Krav-och-use-cases/Gomoku-krav/use-och-test-cases/TC-03%E2%80%93Ogiltigt-drag-p%C3%A5-upptagen-position.md).

I det här grupparbetet har Team 4 tagit fram krav, modeller och testfall för Gomoku (fem i rad). Här finns dokumentationen från kundintervju till acceptanstest.

**[26 testfall](Docs-Krav-och-use-cases/Gomoku-krav/use-och-test-cases/Information-for-alla-tc.md) · [13 användningsfall](#användningsfall) · [Spårbarhetsmatris](Docs-Krav-och-use-cases/Gomoku-krav/09-traceability-matrix.md) · [Testbevis](Docs-Krav-och-use-cases/ACtest-och-bevis/)**

## Testfall

Målet är att få fem stenar i rad vågrätt, lodrätt eller diagonalt. Utöver vinstvillkoren testar vi bland annat turordning, avbrott och hur spelet hanterar användarnas val.

| Scenario | Kontroll | Testfall |
| --- | --- | --- |
| Fem i rad | Ger alla tre riktningar vinst? | [TC-05](Docs-Krav-och-use-cases/Gomoku-krav/use-och-test-cases/TC-05%E2%80%93Fem-i-rad-horisontellt.md), [TC-06](Docs-Krav-och-use-cases/Gomoku-krav/use-och-test-cases/TC-06-fem-i-rad-vertikalt.md), [TC-07](Docs-Krav-och-use-cases/Gomoku-krav/use-och-test-cases/TC-07%E2%80%93Fem-i-rad-diagonalt.md) |
| Nätverksavbrott | Vad händer när en spelare tappar anslutningen? | [TC-19](Docs-Krav-och-use-cases/Gomoku-krav/use-och-test-cases/TC-19%E2%80%93Internetavbrott.md) |
| Integritet | Innehåller spellänken personuppgifter? | [TC-24](Docs-Krav-och-use-cases/Gomoku-krav/use-och-test-cases/TC-24%E2%80%93Ingen-personlig-information-i-lank.md) |
| Avslutad match | Hur påverkar valet av kakor om spelstatus sparas? | [TC-25](Docs-Krav-och-use-cases/Gomoku-krav/use-och-test-cases/TC-25-avsluta-pagaende-match-state-sparas.md), [TC-26](Docs-Krav-och-use-cases/Gomoku-krav/use-och-test-cases/TC-26-avsluta-pagaende-match-state-sparas-inte.md) |

## Krav och systemanalys

Vi utgick från en [kundintervju](Docs-Krav-och-use-cases/Gomoku-krav/intervju-krav-for-icke-funktionella/) och beskrev spelarnas mål, spelreglerna och de krav som går att verifiera. [Begreppslistan](Docs-Krav-och-use-cases/Gomoku-krav/Begreppslista/) förklarar termerna i dokumentationen.

| Dokument | Beskrivning |
| --- | --- |
| [01 – Inledning](Docs-Krav-och-use-cases/Gomoku-krav/01-inledning.md) | Systemets syfte, användare, problemområde och dokumentstruktur |
| [02 – Funktionella krav](Docs-Krav-och-use-cases/Gomoku-krav/02-funktionella-krav.md) | Funktioner och beteenden som systemet ska stödja |
| [03 – Kompletterande krav](Docs-Krav-och-use-cases/Gomoku-krav/03-kompletterande-krav.md) | Krav för bland annat anonymt spelande, cookies, återanslutning och pausning |
| [04 – Icke-funktionella krav](Docs-Krav-och-use-cases/Gomoku-krav/04-icke-funktionella-krav.md) | Krav på bland annat användarvänlighet, responsivitet, prestanda, tillförlitlighet och integritet |
| [05 – Begreppsmodell](Docs-Krav-och-use-cases/Gomoku-krav/05-begreppsmodell.md) | Viktiga begrepp och deras relationer i systemet |
| [06 – User Journey](Docs-Krav-och-use-cases/Gomoku-krav/06-user-journey.md) | Användarens flöde och upplevelse genom systemet |
| [07 – Use Cases Overview](Docs-Krav-och-use-cases/Gomoku-krav/07-use-cases-overview.md) | Översikt över projektets användningsfall |
| [08 – Business Rules](Docs-Krav-och-use-cases/Gomoku-krav/08-business%20rules.md) | Regler som systemet ska följa under en Gomoku-match |
| [09 – Traceability Matrix](Docs-Krav-och-use-cases/Gomoku-krav/09-traceability-matrix.md) | Spårbarhet mellan krav, användningsfall och testfall |

## Användningsfall

Varje [användningsfall](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/) beskriver ett mål som spelaren vill uppnå och vilka alternativa förlopp som kan uppstå.

| ID | Användningsfall |
| --- | --- |
| [UC-01](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-01-starta-en-match.md) | Starta en match |
| [UC-02](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-02-spela-mot-en-dator.md) | Spela mot en dator |
| [UC-03](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-03-valja-svarighetsgrad.md) | Välja svårighetsgrad |
| [UC-04](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-04-anvandaren-spelar-anonym-gdpr.md) | Spela anonymt utan konto |
| [UC-05](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-05-anvandare-for-inget-cookies.md) | Hantera cookies |
| [UC-06](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-06-anvandaren-bjuder-in-med-lank.md) | Bjuda in en vän via länk |
| [UC-07](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-07-spelaren-ansluta-till-en-match.md) | Ansluta till en match |
| [UC-08](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-08-avsluta-pagaende-match.md) | Avsluta en pågående match |
| [UC-09](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-09-spelaren-vill-fortsatta-pagaende-match.md) | Fortsätta en pågående match |
| [UC-10](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-10-spelaren-vill-se-match-resultat.md) | Se matchresultat |
| [UC-11](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-11-spelaren-vill-forts%C3%A4tta-efter-internetavgrott.md) | Fortsätta efter internetavbrott |
| [UC-12](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-12%20%E2%80%93%20Spela-samma-plats.md) | Spela på samma plats |
| [UC-13](Docs-Krav-och-use-cases/Anvandningsfall-for-Gomoku/UC-13-spela-hot-seat-multiplayer.md) | Spela hot-seat multiplayer |

## UML och modeller

| Diagram | Syfte |
| --- | --- |
| [UML-översikt](Docs-Krav-och-use-cases/Gomoku-krav/UML/00-oversikt-Gomoku.md) | Översikt över projektets modeller |
| [Sekvensdiagram](Docs-Krav-och-use-cases/Gomoku-krav/UML/01-sekvensdiagram-Gomoku.md) | Visar kommunikationen mellan systemets delar under ett drag |
| [Aktivitetsdiagram](Docs-Krav-och-use-cases/Gomoku-krav/UML/02-aktivitetsdiagram-Gomoku.md) | Visar spelomgångens arbetsflöde och alternativa vägar |
| [Tillståndsdiagram](Docs-Krav-och-use-cases/Gomoku-krav/UML/03-tillstandsdiagram-Gomoku.md) | Visar hur spelets olika tillstånd förändras under en match |

## Acceptanstest

[Öppna kundacceptanstestet](Docs-Krav-och-use-cases/Gomoku-Kundacceptanstest/) eller [granska testbevisen](Docs-Krav-och-use-cases/ACtest-och-bevis/).

[All projektdokumentation](Docs-Krav-och-use-cases/)

<details>
<summary>Visa projektstrukturen</summary>

```text
GomokuProjektTeam4/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── Docs-Krav-och-use-cases/
│   ├── ACtest-och-bevis/
│   │   ├── AC-testare.md
│   │   └── 15 PNG-bilder med testbevis
│   │
│   ├── Anvandningsfall-for-Gomoku/
│   │   ├── UC-01-starta-en-match.md
│   │   ├── UC-02-spela-mot-en-dator.md
│   │   ├── UC-03-valja-svarighetsgrad.md
│   │   ├── UC-04-anvandaren-spelar-anonym-gdpr.md
│   │   ├── UC-05-anvandare-for-inget-cookies.md
│   │   ├── UC-06-anvandaren-bjuder-in-med-lank.md
│   │   ├── UC-07-spelaren-ansluta-till-en-match.md
│   │   ├── UC-08-avsluta-pagaende-match.md
│   │   ├── UC-09-spelaren-vill-fortsatta-pagaende-match.md
│   │   ├── UC-10-spelaren-vill-se-match-resultat.md
│   │   ├── UC-11-spelaren-vill-fortsätta-efter-internetavgrott.md
│   │   ├── UC-12 – Spela-samma-plats.md
│   │   └── UC-13-spela-hot-seat-multiplayer.md
│   │
│   ├── Gomoku-Kundacceptanstest/
│   │   ├── Gomoku-Kundacceptanstest.md
│   │   └── BILD 1.png
│   │
│   ├── Gomoku-krav/
│   │   ├── Begreppslista/
│   │   │   └── begreppslista-for-gomoku.md
│   │   │
│   │   ├── UML/
│   │   │   ├── 00-oversikt-Gomoku.md
│   │   │   ├── 01-sekvensdiagram-Gomoku.md
│   │   │   ├── 02-aktivitetsdiagram-Gomoku.md
│   │   │   └── 03-tillstandsdiagram-Gomoku.md
│   │   │
│   │   ├── intervju-krav-for-icke-funktionella/
│   │   │   └── Intervju-med-kund-och-krav.md
│   │   │
│   │   ├── use-och-test-cases/
│   │   │   ├── Information-for-alla-tc.md
│   │   │   └── TC-01 till TC-26
│   │   │
│   │   ├── 01-inledning.md
│   │   ├── 02-funktionella-krav.md
│   │   ├── 03-kompletterande-krav.md
│   │   ├── 04-icke-funktionella-krav.md
│   │   ├── 05-begreppsmodell.md
│   │   ├── 06-user-journey.md
│   │   ├── 07-use-cases-overview.md
│   │   ├── 08-business rules.md
│   │   └── 09-traceability-matrix.md
│   │
│   └── readme.md
│
├── .gitignore
├── LICENSE
└── README.md
```

</details>
