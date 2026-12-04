---
title: Tidsregistrering
layout: default
parent: Sekretariatet
nav_order: 50
has_children: true
has_toc: true
---

# Tidsregistrering

<hr style="border: 0; border-top: 3px solid #3A7F3B; margin: 1.5rem 0;" aria-hidden="true">

## Formål

Tidsregistrering skal skabe gennemsigtighed og overblik over, hvordan OS2-sekretariatet anvender sin tid på tværs af produkter, projekter og ydelsesområder. Den skal give et grundlag for dialog om prioritering, kapacitet og ressourceforbrug og være enkel at bruge i hverdagen.

## 1. Grundidé

Vi registrerer tid i [Leantime](https://itk-leantime.itkdev.dk/). Tidsregistreringen tager udgangspunkt i OS2s ydelsesområder og suppleres af opgaver til registrering af intern tid, kompetenceudvikling, transport, pause og fravær.

> **En registrering = ét projekt + én opgave med ét arbejdstype-tag + tid.**

- **Projekt (hvor):** Det produkt, projekt eller sekretariatsarbejde, som tiden vedrører.
- **Opgave (hvad):** Som udgangspunkt en af de foruddefinerede standardopgaver.
- **Tag (type):** Den kategori, der gør det muligt at sammenligne tidsforbrug på tværs af projekter. Tagget er allerede tilknyttet standardopgaven.
- **Tid (hvor længe):** Den anvendte tid, registreret i kvarte timer.

## 2. Vælg projekt

### OS2-produkter og -projekter

Arbejde, der vedrører et bestemt produkt eller projekt, registreres på det pågældende Leantime-projekt, uanset hvilken ydelse der leveres. Eksempler er OS2valghalla, OS2iot og OS2ai.

### Sekretariatsarbejde

Arbejdet registreres på projektet til sekretariatsarbejde, når det vedrører foreningen eller sekretariatet generelt, eller når det er en tværgående indsats, som ikke meningsfuldt kan henføres til ét bestemt produkt eller projekt. Her registreres som udgangspunkt også generel intern tid, kompetenceudvikling, pause og fravær.

### Større indsatser og arrangementer

Større afgrænsede indsatser kan have deres eget projekt, når det er hensigtsmæssigt at følge ressourceforbruget særskilt. Det kan eksempelvis være et større arrangement eller udviklingen af et fælles værktøj.

Kontakt Rasmus, hvis der er behov for at oprette et nyt projekt. Nye projekter oprettes som en kopi af OS2s projektskabelon i Leantime, så de samme standardopgaver og tags er tilgængelige.

## 3. Vælg standardopgave

OS2s projektskabelon indeholder 15 standardopgaver: ti ydelsesområder og fem supplerende registreringsopgaver. Alle er oprettet med et tilhørende tag.

Vælg den standardopgave, der bedst beskriver arbejdets primære formål. Det er formålet med arbejdet, ikke medarbejderens rolle eller arbejdsformen (fx møde, mail eller dokumentation), der afgør kategorien.

Brug standardopgaverne til almindelig tidsregistrering. Der er ikke behov for at oprette en ny opgave for hvert møde eller hver mindre aktivitet. Har du behov for en særskilt opgave til en konkret leverance eller opfølgning, kan du oprette den og tilknytte det relevante eksisterende tag.

[Oversigt over standardopgaver](opgaver_tidsregistrering){: .btn }

## 4. Tags og rapportering

Tags gør det muligt at opgøre ressourceforbruget pr. ydelsesområde på tværs af projekter. Supplerende registreringer kan opgøres særskilt.

Standardopgaverne er allerede tagget. Ved oprettelse af egne opgaver skal du tilknytte ét eksisterende arbejdstype-tag. Undgå egne varianter af tags, da forskellige stavemåder kan give uensartede rapporter.

[Oversigt over tags og deres anvendelse](tags_tidsregistrering){: .btn }

## 5. Registrering i Leantime

1. Åbn Leantime og gå til Timetable → New registration (tidsregistrering → ny registrering).
2. Vælg den relevante opgave på det rigtige projekt.
3. Angiv tidsforbrug (Time spent) og dato.
4. Gem registreringen.

Hvis du har behov for en særskilt opgave, skal den oprettes på det relevante projekt og forsynes med et eksisterende arbejdstype-tag, inden du registrerer tiden.

```mermaid
flowchart TD
  A([Start]) --> B[Vælg relevant projekt]
  B --> C{Passende standardopgave eller eksisterende opgave?}
  C -- Ja --> D[Vælg opgaven]
  C -- Nej --> E[Opret særskilt opgave på projektet]
  E --> F[Tilknyt eksisterende arbejdstype-tag]
  F --> D
  D --> G[Angiv dato og tidsforbrug]
  G --> H[Gem registrering]
  H --> I([Færdig])
```

## 6. Eksempler

| Aktivitet | Projekt | Standardopgave |
|---|---|---|
| Facilitering af styregruppemøde i OS2iot | OS2iot | Governance og organisationsudvikling |
| Teknisk gennemgang af OS2ai | OS2ai | IT-arkitektur og teknisk kvalitet |
| Udarbejdelse af en generisk governance-skabelon | Sekretariatsarbejde | Fælles værktøjskasse, metoder og principper |
| Strategisk dialog med KL | Sekretariatsarbejde | Interessevaretagelse og strategiske relationer |
| Fakturabehandling for OS2valghalla | OS2valghalla | Forretningsdrift og administration |
| Generelt internt sekretariatsmøde | Sekretariatsarbejde | Internt møde (ITK, OS2) |

## 7. Regler og gode vaner

- Registrer løbende og anvend samme kategorisering på tværs af projekter.
- Del tiden op, hvis arbejdet meningsfuldt kan fordeles på flere projekter eller ydelsesområder. Registrer ikke samme tid flere gange.
- Møder, mails og dokumentation registreres efter deres faglige formål. Intern tid bruges til generelle interne møder uden et tydeligt ydelsesformål.
- Transport uden aktivt arbejde registreres som transport, når den indgår i den tid, der skal registreres. Arbejde under transport registreres efter arbejdets formål.
- Alt registreringspligtigt fravær registreres som Fravær uden angivelse af årsag.
- Brug de eksisterende tags og standardopgaver. Hvis en kategori gentagne gange ikke dækker behovet, så tag det op i sekretariatet.

## 8. Brug af tidsdata

Tidsdata giver mulighed for at følge ressourceforbrug både pr. projekt og pr. ydelsesområde. De fem supplerende kategorier skal kunne vises særskilt fra ydelsesområderne. Tidsforbrug viser, hvor ressourcerne anvendes, men er ikke i sig selv et mål for kvalitet, værdi eller produktivitet.

Ved sammenligning med tidligere perioder skal der tages højde for ændringen i opgave- og tagstrukturen.
