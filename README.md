# Haven — Arabic Learning Website

![Overview: Haven | ملاذ](readme-assets/overview.svg)

**Arabic educational outreach · Bootstrap-based landing page**

A website introducing the Malaz (ملاذ) learning initiative, with a topic-browsing experience, a channel introduction and frequently asked questions.

[**Open the existing interactive website →**](https://boodybo.github.io/Haven/)

## 01 · Visitor navigation

The static interface helps visitors understand the initiative, browse learning topics and reach existing information or contact sections. No backend learning system is implied.

```mermaid
flowchart LR
    S0["Visitor lands on website"]:::input
    S1["Introduction to Malaz"]:::logic
    S2["Browse learning topics"]:::logic
    S3["Topic sections / resource<br/>links"]:::data
    S4["FAQ and contact<br/>information"]:::output
    S0 --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    classDef input fill:#123E43,stroke:#2DD4BF,color:#E6FFFB,stroke-width:2px
    classDef logic fill:#173C62,stroke:#60A5FA,color:#EFF6FF,stroke-width:2px
    classDef data fill:#553E20,stroke:#F59E0B,color:#FFF7DB,stroke-width:2px
    classDef output fill:#184A36,stroke:#4ADE80,color:#ECFDF5,stroke-width:2px
    classDef guard fill:#334155,stroke:#94A3B8,color:#F1F5F9,stroke-width:2px
```

**Color key:** Teal = input · Blue = processing / learning · Amber = reference / storage · Green = output · Slate = review / constraints

## 02 · What to explore

- Arabic landing page and browsing sections.
- FAQ and contact layout.
- Existing Bootstrap 5 topic-listing template adapted for the initiative.

## 03 · Run locally

Clone or download this repository and open [`index.html`](index.html) in a modern browser. Keep the source and adjacent asset paths intact.

- [`index.html`](index.html)

## 04 · Scope and attribution

This is an adapted website design rather than a custom learning-management system. Retain the original template credit and media licenses. Existing media and third-party licensing should be reviewed before further redistribution.
