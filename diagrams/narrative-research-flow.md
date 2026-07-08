# 叙事研究可视化（Mermaid）

> GitHub 直接渲染，可截图用于论文/科普。把示例标签替换成你自己的故事内容。

## 1 · 叙事研究操作循环

```mermaid
flowchart TD
    A["00 该不该用叙事研究<br/>分析单位=故事而非码"] --> B["01 选取向 + 声明立场"]
    B --> C["02 叙事型研究问题<br/>如何经历/如何转变"]
    C --> D["03 抽样：少而深 + 关系进入"]
    D --> E["04 生成田野文本<br/>邀请故事，不审问"]
    E --> F["05 情节化 + restory<br/>碎片→连贯故事"]
    F --> G["06 选分析做法<br/>主题/结构/对话-表演/视觉"]
    G --> H["08 信实度：叙事真实"]
    H --> I["10 成文：故事+解释"]
    E -. 关系伦理/反身性 09 .-> F
    F -. 持续回到田野文本 .-> E
```

## 2 · Polkinghorne 两路（最易混）

```mermaid
flowchart LR
    S["田野文本（碎片）"] --> Q{"你要什么产物？"}
    Q -->|"跨故事的共同点"| AN["Analysis of narratives<br/>范式认知·归类<br/>故事 → 共同主题"]
    Q -->|"这一个故事的整体"| NA["Narrative analysis<br/>叙事认知·情节化<br/>要素 → 一个连贯故事"]
    AN --> AN2["产物=主题/类型表"]
    NA --> NA2["产物=能解释结局的故事"]
```

## 3 · 三维叙事探究空间

```mermaid
flowchart TD
    E["一个经验片段"] --> T["时间性<br/>过去—现在—未来"]
    E --> So["社会性<br/>内在情感 × 外在情境"]
    E --> P["地点<br/>发生在哪里"]
    T --> R["回置情境后的重述<br/>research text"]
    So --> R
    P --> R
```

## 4 · Labov 叙事结构六要素

```mermaid
flowchart LR
    A["点题<br/>Abstract"] --> B["定向<br/>Orientation"]
    B --> C["复杂行动<br/>Complicating action"]
    C --> D["评价 ★<br/>Evaluation<br/>故事的“点”"]
    D --> E["结果<br/>Resolution"]
    E --> F["回结<br/>Coda"]
```

## 5 · restorying 五步

```mermaid
flowchart TD
    A["整体细读<br/>这是关于什么的故事"] --> B["抽取叙事元素<br/>事件/时间/地点/人物/转折"]
    B --> C["时间重排<br/>叙述顺序 vs 事件顺序"]
    C --> D["情节化配置<br/>找 plot：开端-发展-转折-结局"]
    D --> E["回置三维空间<br/>时间性/社会性/地点"]
    E --> F["成员核查 → 研究文本"]
```

## 6 · 五大取向速览

```mermaid
mindmap
  root(("叙事研究取向"))
    Clandinin&Connelly
      三维叙事探究空间
      field texts→research texts
    Polkinghorne
      analysis of narratives
      narrative analysis
    Riessman
      主题/结构
      对话-表演/视觉
    Labov
      叙事六要素
    批判叙事探究
      权力·边缘·反身性
```
