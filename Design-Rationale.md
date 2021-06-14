# Table of Contents

- [Debriefing](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#debriefing)
  - [Opdracht](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#opdracht)
  - [Plan van Aanapak](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#plan-van-aanpak)
    - [Hoofdvraag](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#hoofdvrag)
    - [Requirements List](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#requirements-list-moscow)
  - [Planning](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#planning)
- [Oplossing]()
  - [Design]()
    - [Iteratie 1]()
    - [Iteratie 2]()
  - [Code]()
    - [Nuxt](https://github.com/MarvinMichel/prapla/wiki/Nuxt)
    - [MongoDB](https://github.com/MarvinMichel/prapla/wiki/MongoDB)
    - [Cloudinary](https://github.com/MarvinMichel/prapla/wiki/Cloudinary)
    - [Moduleren](https://github.com/MarvinMichel/prapla/wiki/Moduleren)
- [Conclusie ofzo]()

# Debriefing
**Applicatie:** Praatje-Plaatje(PraPla) <br />
**Tijdsduur:** 5 weken  <br />
**Onderzoeksdoel:** Een validatie van het product Prapla door eindgebruikers en stakeholders, en een inventarisatie van benodigde technologie en content voor een MVP.  <br />
**Design Challenge:** Onderzoek met werkende prototypes de mogelijkheden van een combinatie front-end en een voice platform, met name de Mozilla Web Speech API.  <br />
**Stakeholders:** Yuri (Product Owner), de OBA Nieuw West, onderzoeksgroep HvA Applied AI en een NT2 voorschool. (Wellicht ook Mozilla).  <br />
**Doelgroep:** Kinderen tussen van 4 tot 6 jaar oud, die niet goed Nederlands praten.

## Opdracht
Als team gaan we aan de slag om een prototype te maken van de interactie van het kind met Praatje-Plaatje. Praatje-Plaatje is een web-applicatie voor jonge kinderen die geen goed Nederlands spreken, om spelenderwijs de taal te leren. Hiermee willen we voorkomen dat zij een taalachterstand ontwikkelen en achterlopen met de lesstof op de basisschool.

Het is de bedoeling dat we eerst onderzoek gaan doen naar de bruikbaarheid en privacy omgang van de Mozilla Web Speech API in het Nederlands. Vanuit daar kunnen we een interface bouwen en ontwerpen voor kinderen om de oefeningen op te doen. Er moet ook een CMS systeem zijn om de oefeningen bij te houden. Voor nu mag dit ook een Excel sheet zijn (er is eerder al een CMS systeem ontwikkelt). De focus ligt nu vooral op het combineren van de front-end en de speech-interface.

## Plan van aanpak

### Hoofdvraag

- **Is Mozilla Web Speech API een geschikt platform voor Prapla?**

De Mozilla Web Speech API werkt (nog) niet goed in het Nederlands. De Nederlandse dataset levert niet altijd betrouwbare en valide resultaten De vraag is in hoeverre dit het geval is. Ook zijn de privacy issues niet duidelijk. Mocht deze onderzoeksvraag met **nee** beantwoord worden, zoeken we een alternatief.

### Requirements-list (MoSCoW)

- **Must Haves:**
- [x] Onderzoeksrapport over de resultaten en privacy van Mozilla Web Speech API
- [x] Een Nederlandstalige versie van de huidige Phase Matcher
- [x] Een connectie met een externe dataset van woorden
- [x] Feedback wanneer de gebruiker moet praten/luisteren

---

- **Should Haves:**
- [x] Afbeeldingen bij de woordjes
- [ ] Een CMS om woorden en afbeeldingen te beheren

---

- **Could Haves:**
- [ ] Vier verschillende categorieën van oefeningen

---

- **Would Haves:**
- [x] Nieuwe vormgeving voor de interface van het kind
- [ ] Een alternatief voor de knop voor spraakherkenning
- [ ] Spraak animatie op basis van een speech equalizer

## Planning

***Elke maandag, 10:00***
Voortgangsgesprek met coach (Koop)

***Elke vrijdag, 10:00***
Sprint pitch met opdrachtgever (Yuri)

***Elke vrijdag, 13:30***
Code review en code merging