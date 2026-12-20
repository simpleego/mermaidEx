
```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontFamily": "Times New Roman, serif",
    "fontSize": "20px",
    "primaryColor": "#ffffff",
    "primaryTextColor": "#111111",
    "primaryBorderColor": "#aaaaaa",
    "lineColor": "#aaaaaa",
    "edgeLabelBackground": "#ffffff"
  },
  "themeCSS": ".node rect { rx: 50%; ry: 50%; width: 66px; height: 66px; x: -33px; y: -33px; stroke-width: 1px; } .edgePath path, .transition { stroke-width: 1px; }",
  "state": {
    "padding": 24,
    "nodeSpacing": 54,
    "rankSpacing": 70
  }
}}%%
stateDiagram-v2
    direction LR

    state "𝑥₁" as x1
    state "𝑥₂" as x2
    state "𝑦" as y

    x1 --> y : 𝑤₁
    x2 --> y : 𝑤₂

    classDef neuron fill:#ffffff,stroke:#aaaaaa,stroke-width:1px,color:#111111
    class x1,x2,y neuron
```

