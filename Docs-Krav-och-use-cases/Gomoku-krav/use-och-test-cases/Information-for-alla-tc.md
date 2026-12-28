# Gomoku · 26 testfall

Varje testfall (TC) är kopplat till ett användningsfall (UC) eller ett icke-funktionellt krav (NFR). Klicka på ett testfallsnummer för att se förutsättningar, teststeg och förväntat resultat.

## Spelregler och matchflöde

| Testfall | Vad som kontrolleras | Spårbarhet |
| --- | --- | --- |
| [TC-01](./TC-01starta-en-match.md) | Starta en match | UC-01 |
| [TC-02](./TC-02%E2%80%93Spela-mot-datorn.md) | Spela mot datorn | UC-02 |
| [TC-03](./TC-03%E2%80%93Ogiltigt-drag-p%C3%A5-upptagen-position.md) | Avvisa drag på en upptagen position | UC-02 |
| [TC-04](./TC-04%20%E2%80%93Bara-sin-tur.md) | Kontrollera att spelarna följer turordningen | UC-02, UC-07 |
| [TC-05](./TC-05%E2%80%93Fem-i-rad-horisontellt.md) | Fem i rad vågrätt | UC-02, UC-10 |
| [TC-06](./TC-06-fem-i-rad-vertikalt.md) | Fem i rad lodrätt | UC-02, UC-10 |
| [TC-07](./TC-07%E2%80%93Fem-i-rad-diagonalt.md) | Fem i rad diagonalt | UC-02, UC-10 |
| [TC-08](./TC-08-Inga-drag-efter-en-vinst.md) | Förhindra fler drag efter vinst | UC-10 |
| [TC-09](./TC-09%E2%80%93Oavgjort.md) | Oavgjord match | UC-10 |
| [TC-10](./TC-10%E2%80%93Starta-ny-match-efter-avslutad.md) | Starta en ny match efter avslutat parti | UC-10 |

## Inställningar, nätverk och spelstatus

| Testfall | Vad som kontrolleras | Spårbarhet |
| --- | --- | --- |
| [TC-11](./TC-11%E2%80%93V%C3%A4lja-sv%C3%A5righetsgrad.md) | Välja svårighetsgrad | UC-03 |
| [TC-12](./TC-12-Spela-anonymt.md) | Spela anonymt | UC-04 |
| [TC-13](./TC-13%E2%80%93Hantera-cookies.md) | Hantera kakor (cookies) | UC-05 |
| [TC-14](./TC-14%E2%80%93Skapa-och-kopiera-spell%C3%A4nk.md) | Skapa och kopiera en spellänk | UC-06 |
| [TC-15](./TC-15%E2%80%93Ansluta-till-match-via-l%C3%A4nk.md) | Ansluta till en match via en länk | UC-07 |
| [TC-16](./TC-16%E2%80%93Ansluta-till-ogiltig-match.md) | Hantera försök att ansluta till en ogiltig eller full match | UC-07 |
| [TC-17](./TC-17%E2%80%93Spela-fran-samma-plats.md) | Spela från samma plats | UC-13 |
| [TC-18](./TC-18%E2%80%93Bevara-matchens-state.md) | Bevara spelstatus | UC-09, UC-12 |
| [TC-19](./TC-19%E2%80%93Internetavbrott.md) | Hantera ett internetavbrott | UC-11 |
| [TC-20](./TC-20%E2%80%93Samma-state-hos-b%C3%A5da-online-spelarna.md) | Visa samma spelstatus för båda spelarna online | UC-12 |

## Icke-funktionella krav

| Testfall | Vad som kontrolleras | Spårbarhet |
| --- | --- | --- |
| [TC-21](./TC-21%E2%80%93Responsiv-design.md) | Responsiv design | NFR-02, NFR-15 |
| [TC-22](./TC-22%E2%80%93Webbl%C3%A4sare-utan-installation.md) | Spela i webbläsaren utan installation | NFR-05, NFR-14 |
| [TC-23](./TC-23%E2%80%93Visuell-stabilitet.md) | Visuell stabilitet | NFR-09 |
| [TC-24](./TC-24%E2%80%93Ingen-personlig-information-i-lank.md) | Kontrollera att spellänken saknar personuppgifter | NFR-08, NFR-10 |

## Avsluta en pågående match

| Testfall | Vad som kontrolleras | Spårbarhet |
| --- | --- | --- |
| [TC-25](./TC-25-avsluta-pagaende-match-state-sparas.md) | Avsluta med sparad spelstatus när spelaren har godkänt kakor | UC-08 |
| [TC-26](./TC-26-avsluta-pagaende-match-state-sparas-inte.md) | Avsluta utan sparad spelstatus när spelaren har nekat kakor | UC-08 |
