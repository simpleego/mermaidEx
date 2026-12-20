```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontFamily": "Times New Roman, serif",
    "fontSize": "20px",
    "lineColor": "#aaaaaa",
    "edgeLabelBackground": "#ffffff"
  },
  "flowchart": {
    "curve": "linear",
    "nodeSpacing": 54,
    "rankSpacing": 70,
    "padding": 44,
    "htmlLabels": false
  }
}}%%
flowchart LR
    x1(("𝑥₁")) -->|𝑤₁| y(("𝑦"))
    x2(("𝑥₂")) -->|𝑤₂| y

    classDef neuron fill:#fff,stroke:#aaa,stroke-width:1px,color:#111
    class x1,x2,y neuron
    linkStyle default stroke:#aaa,stroke-width:1px,color:#111
```
