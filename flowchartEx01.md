```mermaid
---
config:
  theme: base
  themeVariables:
    fontFamily: Times New Roman, serif
    fontSize: 20px
    lineColor: "#aaa"
    primaryColor: "#fff"
    primaryBorderColor: "#aaa"
    primaryTextColor: "#111"
    edgeLabelBackground: "#fff"
  themeCSS: |
    .node rect.basic {
      rx:33px;
      ry:33px;
      width:66px;
      height:66px;
      x:-33px;
      y:-33px;
      stroke-width:1px;
    }
    .node[id*='-x1-'] {transform:translate(40px,40px);}
    .node[id*='-x2-'] {transform:translate(40px,160px);}
    .node[id*='-y-'] {transform:translate(180px,100px);}
    .edgePaths path {stroke-width:1px;}
    .edgePaths path:first-child {d:path('M70 53 L147 85');}
    .edgePaths path:last-child {d:path('M70 147 L147 115');}
    .edgeLabels g.edgeLabel:first-child {transform:translate(108.5px,69px);}
    .edgeLabels g.edgeLabel:last-child {transform:translate(108.5px,131px);}
    .edgeLabel p {background-color:#fff!important;color:#111!important;}
---
stateDiagram-v2
    direction LR

    state "𝑥₁" as x1
    state "𝑥₂" as x2
    state "𝑦" as y

    x1 --> y : 𝑤₁
    x2 --> y : 𝑤₂
```
