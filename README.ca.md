> 🌐 **Languages:** [English](README.md) · **Català**

# katalia-structure

Arquitectura de **[Katalia.net](https://katalia.net)** i de l'equip d'agents de **Grok Bot** que la construeix i l'opera.

> Aquest repositori documenta *com està muntat* el projecte. No inclou resultats, dades de clients ni codi font.

---

## 1. Què és Katalia i quin problema resol

Katalia.net és una plataforma B2B que ajuda compradors, distribuïdors i equips de compres internacionals a descobrir fabricants catalans preparats per exportar.
Moltes capacitats industrials de Catalunya són difícils de trobar, comparar i entendre des de fora.
Katalia les fa visibles amb perfils estructurats, un catàleg de productes vinculat a cada fabricant i context editorial i de mercat.
No és un *marketplace* genèric: no hi ha *checkout*, el comprador contacta directament amb la fàbrica.

---

## 2. Arquitectura i especialitats tècniques

| Peça | Què fa | Estat |
|---|---|---|
| **Directori de fabricants** | Perfils estructurats per sector, capacitats i encaix exportador. Cada empresa es revisa abans de publicar-la. | Actiu |
| **Catàleg de productes** | Aparador comercial sense *checkout*; cada producte enllaça amb l'empresa que el fabrica. | Actiu |
| **Alta de fabricants** | Procés de sol·licitud revisat per unir-se a la plataforma i publicar el catàleg. | Actiu |
| **Stories & Data** | Secció editorial en anglès: guies de mercats, normatives, sectors i relat industrial català. | Actiu |
| **Market Data** | Dades oficials de comerç exterior de fonts públiques (Idescat i ACCIÓ), sincronitzades periòdicament. | Actiu |
| **Assistent d'IA al web** | Respon preguntes sobre les empreses de Katalia i encamina les consultes. | Actiu (xat) |
| **Motor SEO i GEO** | Optimització per a cercadors i per aparèixer i ser citat en respostes d'assistents d'IA. | Actiu (operat per agents) |
| **Detecció de demanda internacional** | Lectura de butlletins d'oportunitats per identificar quins països busquen quin tipus de fabricant. | Actiu (fase inicial) |
| **Capa audiovisual** | Canal de YouTube editorial (*"Inside Europe's industrial heart"*) amb formats Inside, Stories, Insights i Shorts; veu sintètica per a locucions. | En construcció |
| **Assistent de veu** | Interacció per veu amb compradors. | Roadmap |
| **Base de coneixement** | Vault d'Obsidian amb tauler visual (Kanvas). | Prova / roadmap |

---

## 3. L'equip de bots de Grok Bot

Katalia s'opera amb un **equip multi-agent construït sobre Grok Bot**. Cada agent de Grok Bot té un rol acotat, eines pròpies i memòria persistent; es coordinen en **sales de grup**, comparteixen **skills** reutilitzables i executen **rutines** programades. Una persona (el fundador) dirigeix l'equip i aprova tot el que surt a l'exterior.

### 3.1 Esquema general

```mermaid
flowchart TD
    H["👤 Direcció humana<br/>aprovació final"]

    subgraph GB["Grok Bot · equip multi-agent"]
        MD["Marketing Director<br/>planificació, fonts i coordinació"]

        subgraph S1["Sala: Content Team"]
            CM["Content Manager"]
            DS["Design Studio"]
            SM["Social Media Manager"]
            YT["YouTube Specialist"]
        end

        subgraph S2["Sala: Coordinació"]
            C1["Marketing Director · Content Manager<br/>Social Media · SEO · Analytics"]
        end

        subgraph S3["Sala: Web, SEO i GEO"]
            SEO["SEO Specialist"]
            GEO["GEO Specialist"]
            LB["Linkbuilding"]
            AN["Analytics"]
        end

        SK[["Skills compartides<br/>katalia-* · geo-*"]]
        RT[["Rutines programades"]]
    end

    subgraph T["Eines i serveis"]
        GS[("Google Sheets<br/>tauler de coordinació")]
        WP[("WordPress<br/>esborranys i mèdia")]
        GA[("GA4 · Search Console")]
        CH[("YouTube · LinkedIn")]
    end

    H --> MD
    MD --> S1
    MD --> S2
    S2 -.-> S3
    YT -->|reporta a| SM
    LB -->|adjunt de| SEO
    SK -.-> S1
    SK -.-> S3
    RT -.-> MD
    S1 --> T
    S3 --> T
    T -->|esborranys per revisar| H
```

### 3.2 Els 9 agents

| Àrea | Agent | Paper |
|---|---|---|
| Direcció | **Marketing Director** | Planifica i coordina. Segueix l'agenda de webinars d'ACCIÓ i ICEX, recull materials, analitza oportunitats internacionals i manté el tauler de tasques de tot l'equip. |
| Contingut | **Content Manager** | Analitza webinars, PDF i presentacions i redacta articles (primer en anglès) com a esborranys a WordPress. |
| Contingut | **Design Studio** | Imatges destacades, infografies i visuals per a xarxes, coherents amb l'estil del portal i només amb dades facilitades pel redactor. |
| Canals | **Social Media Manager** | Estratègia i calendari de xarxes; adapta articles a posts (sobretot LinkedIn) en anglès britànic. Coordina YouTube, Instagram i TikTok. |
| Canals | **YouTube Specialist** | Línia editorial del canal, guions, títols, miniatures i Shorts. Converteix aprenentatges en skills. Reporta al Social Media Manager. |
| Visibilitat | **SEO Specialist** | Paraules clau, metadades, enllaçat intern, dades estructurades i traduccions, sempre sobre esborranys. |
| Visibilitat | **GEO Specialist** | Mesura i millora com apareix i es cita Katalia en respostes de motors i assistents d'IA. |
| Visibilitat | **Linkbuilding** | Adjunt de SEO: presència en directoris, fòrums i webs institucionals, qualitat per sobre de quantitat. |
| Dades | **Analytics** | GA4 i Search Console amb permisos limitats; informes i propostes de mesura, sense canviar configuració sense aprovació. |

### 3.3 Les 3 sales de coordinació

| Sala | Membres | Funció |
|---|---|---|
| **Content Team** | Marketing Director, Content Manager, Design Studio, Social Media Manager, YouTube Specialist | Producció i distribució de contingut. |
| **Coordinació** | Marketing Director, Content Manager, Social Media Manager, SEO Specialist, Analytics | Prioritats, calendari i lectura de dades entre àrees. |
| **Web, SEO i GEO** | SEO Specialist, GEO Specialist, Linkbuilding, Analytics | Posicionament, visibilitat en IA, autoritat i mesura. |

En cada sala, un missatge sense destinatari el respon l'agent el rol del qual el cobreix; la resta només intervé si aporta alguna cosa.

### 3.4 Les 8 skills compartides

Les skills estandarditzen el coneixement perquè qualsevol agent apliqui el mateix criteri:

- `katalia-article-format` — regles editorials i de format dels articles.
- `katalia-content-overlap-check` — evita solapaments amb articles publicats o esborranys.
- `geo-prompt-bank` — banc de preguntes reals de compradors per mercats i idiomes.
- `geo-ai-visibility-audit` — auditoria de la presència de la marca en respostes d'IA.
- `geo-appearance-report` — recollida i informe d'aparicions i citacions.
- `geo-competitor-citation-map` — quins llocs recomana la IA, què citen i per què.
- `geo-ai-preferred-page-types` — tipus de pàgina que els assistents prefereixen citar.
- `geo-search-console-signals` — de dades de Search Console a prioritats GEO.

### 3.5 Rutines

- Revisió de fonts dues vegades per setmana: invitacions a webinars, materials publicats i terminis.
- Vigilància de convocatòries d'ajuts rellevants, silenciosa si no hi ha novetats.
- Neteja setmanal del tauler: les tasques acabades passen a l'arxiu.
- Consum acotat: les rutines només avisen quan hi ha alguna cosa accionable.

### 3.6 Governança *human-in-the-loop*

| Els agents ho fan sols | Requereix aprovació humana explícita |
|---|---|
| Recerca i vigilància de fonts | Publicar articles, posts o vídeos |
| Anàlisi de materials i dades | Enviar correus o missatges externs |
| Esborranys (text, visuals, posts, guions) | Inscripcions i formularis |
| Optimització sobre esborranys | Despeses |
| Organització interna (tasques, fulls, notes) | Canvis de configuració a web o analítica |

Principis: res surt a l'exterior sense revisió; els vídeos es pugen en privat fins a la validació; no s'inventen dades; les credencials es guarden com a secrets i no s'exposen mai; els casos reals s'anonimitzen si la font no és pública.

### 3.7 Tres fluxos de feina que ja funcionen

**1. De fonts institucionals a esborrany editorial**

```mermaid
flowchart LR
    A["Webinars ACCIÓ / ICEX"] --> B["Marketing Director<br/>seguiment i detecció de materials"]
    B --> C["Content Manager<br/>control de solapament"]
    C --> D["Redacció en anglès<br/>esborrany a WordPress"]
    D --> E{"Revisió humana"}
```

El Marketing Director segueix l'agenda i detecta quan es publiquen enregistraments i presentacions; els passa al Content Manager, que comprova el solapament amb la skill corresponent, redacta en anglès i deixa l'esborrany per revisar.

**2. Intel·ligència de demanda internacional (Radar d'ACCIÓ)**

```mermaid
flowchart LR
    A["Butlletí d'oportunitats"] --> B["Extracció: país demandant,<br/>sector, tipus de fabricant"]
    B --> C["Registre estructurat<br/>a Google Sheets"]
    C --> D["Content Team<br/>línies de contingut i indexació"]
```

Cada frase del tipus «empresa de X busca fabricants de Y» es converteix en una fila per país i sector. El patró acumulat indica quins mercats reforçar al web i quins sectors indexar.

**3. Ecosistema de visibilitat (SEO, GEO, disseny i canals)**

```mermaid
flowchart LR
    A["GEO: mencions en IA"] --> C["Prioritats de visibilitat"]
    B["SEO: cerca orgànica"] --> C
    C --> D["Design Studio<br/>visuals en esborrany"]
    D --> E["Social Media · YouTube<br/>peces preparades"]
    E --> F{"Aprovació humana"}
```

---

## 4. Stack d'eines i serveis

- **Grok Bot** — agents, sales de grup, skills, memòria i rutines.
- **WordPress** — portal, directori, catàleg i secció editorial (esborranys via REST API).
- **Google Workspace / Google Sheets** — tauler de coordinació de l'equip.
- **Google Analytics 4** i **Google Search Console** — mesura i indexació.
- **YouTube** i **LinkedIn** — canals de difusió.
- **ElevenLabs** — veu sintètica per a locucions de vídeo.
- **GitHub** — documentació i control de versions.
- **Obsidian / Kanvas** — gestió de coneixement (en prova).
- **Fonts públiques de dades**: Idescat, ACCIÓ, ICEX.

---

## 5. Estat actual i roadmap

**Actiu**
- Portal amb directori, catàleg, alta revisada de fabricants, Stories & Data, Market Data i assistent de xat.
- Equip de 9 agents de Grok Bot en 3 sales, amb skills compartides, rutines i governança human-in-the-loop.
- Fluxos de fonts institucionals i de detecció de demanda internacional en marxa.

**Següents passos**
1. Acumular dades de demanda internacional i convertir-les en prioritats de països i sectors.
2. Ampliar la visibilitat per país (SEO multillengua) i la presència en respostes d'IA (GEO).
3. Consolidar la capa audiovisual: vídeos editorials i Shorts.
4. Base de coneixement a Obsidian / Kanvas connectada amb l'equip d'agents.
5. Explorar un assistent de veu per a compradors internacionals.
