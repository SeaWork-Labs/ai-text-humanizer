---
name: "ai-text-humanizer"
version: "2.0.0"
display_name: "AI味去除器"
display_name_en: "AI Text Humanizer"
description_zh: "专业去除AI生成文本的机械感，支持10+世界语言，输出改写文本和AI味评分对比，确保本土原汁原味。"
description_en: "Professional AI text humanizer that removes machine-like patterns from AI-generated text. Supports 10+ world languages with native cultural authenticity. Outputs rewritten text with AI-detection score comparison."
description: "专业去除AI生成文本的机械感，支持10+世界语言（中/英/日/韩/西/法/德/俄/葡/意），确保本土原汁原味。Invoke when user asks for 去除AI味、AI味检测、文本去AI化、改写文章、humanize AI text related to text rewriting in any language."
---

# AI味去除器（v2.0 多语言版）

专业去除 AI 生成文本的机械感和公式化痕迹，让文字回归自然、有温度的人感表达。**支持 10+ 世界语言**，每种语言独立适配本土表达习惯、文化语境和语言特征，确保改写后「原汁原味」。

---

## 何时使用

当用户出现以下意图时，立即调用本技能：
- 用户说"去除AI味"、"去AI化"、"这段文字太像AI了"
- 用户说"帮我改写得像人写的"、"让文章更自然"、"humanize this text"
- 用户粘贴一段文本并说"优化一下"、"改写一下"、"rewrite this"
- 用户提到"AI检测"、"humanize"、"人感改写"、"make it sound more human"
- **任何语言**的文本都能处理，自动识别语言

---

## 使用方式

### 步骤 1：获取文本 + 自动识别语言

用户粘贴需要改写的文本。自动检测语言类型。

**支持语言清单**：

| 语言 | 代码 | 本土适配重点 |
|------|------|-------------|
| 🇨🇳 中文（简体） | zh-CN | 互联网黑话、公文腔、小红书体、学术八股 |
| 🇨🇳 中文（繁体） | zh-TW | 繁体语境、台湾常用语、港式表达 |
| 🇬🇧 英语 | en | 学术八股、商务套话、冗长被动句 |
| 🇯🇵 日语 | ja | 敬语过度、丁寧語堆砌、定型文结构 |
| 🇰🇷 韩语 | ko | 书面语过度、敬语句式、新闻式表达 |
| 🇪🇸 西班牙语 | es | 句式冗长、被动结构堆砌、学术套话 |
| 🇫🇷 法语 | fr | 复杂句式堆叠、学术化表达、过度正式 |
| 🇩🇪 德语 | de | 嵌套复合句、名词堆叠、官僚德语 |
| 🇷🇺 俄语 | ru | 长句堆叠、被动结构、公文式表达 |
| 🇵🇹 葡萄牙语 | pt | 句式冗长、学术套话、过度正式 |
| 🇮🇹 意大利语 | it | 句式冗长、修辞过度、学术八股 |

如无法自动判断，询问用户。混合语言文本按占比最高的语言处理。

### 步骤 2：确认场景

判断文本类型，三种场景自动适配：

| 场景 | 说明 | 改写策略 |
|------|------|---------|
| **内容创作** | 博客/社媒/专栏/个人文章 | 加入个人视角、口语化、长短句交错、本土俚语/习语 |
| **学术论文/报告** | 论文/研究报告/技术文档 | 保留专业性，打破公式化结构，调整被动语态 |
| **商务/工作** | 邮件/汇报/提案/沟通 | 精简冗余、干练直接、行动导向 |

如无法自动判断，询问用户。未指定时默认按「内容创作」处理。

### 步骤 3：AI 味识别（按语言独立检测）

扫描文本，从四个层面识别 AI 特征。**每种语言有独立的特征词库和检测逻辑。**

#### 词汇层面

| 语言 | AI 高频词 / 句式特征 |
|------|---------------------|
| **中文** | 「在当今...的时代」「值得注意的是」「综上所述」「不仅...而且」「深入探讨」「至关重要」「不可或缺」「旨在」「赋能」「抓手」「复盘」「对齐」「拉通」「打通」「降本增效」「数字化转型」「底层逻辑」「顶层设计」「闭环」「生态」「赛道」「痛点」「心智」「品效合一」「人货场」 |
| **英语** | "It is worth noting that" / "In conclusion" / "In today's fast-paced world" / "Furthermore" / "Moreover" / "Additionally" / "It is important to recognize that" / "plays a crucial role" / "in order to" / "utilize" / "facilitate" / "leverage" / "synergy" / "paradigm shift" / "cutting-edge" / "groundbreaking" / "pivotal" / "integral" |
| **日语** | 「～において」「～を踏まえ」「～であると言える」「～を目的とする」「～に関して」「～によると」「さらに」「また」「そして」「したがって」「～といえる」「～を通じて」「～を図る」「～を実現する」「先進的な」「革新的な」 |
| **韩语** | 「~에 있어서」「~을 통하여」「~을 목적으로」「~에 관하여」「~에 따르면」「또한」「게다가」「따라서」「~라고 할 수 있다」「~을 도모하다」「~을 실현하다」「혁신적인」「선진적인」「핵심적인」 |
| **西班牙语** | "En la actualidad" / "En conclusión" / "Cabe destacar que" / "Es importante señalar que" / "Además" / "Asimismo" / "Por otra parte" / "En consecuencia" / "con el fin de" / "con el objetivo de" / "desempeña un papel crucial" / "revolucionario" / "innovador" |
| **法语** | "Il convient de noter que" / "En conclusion" / "À l'ère du numérique" / "Il est important de souligner que" / "En outre" / "Par ailleurs" / "De plus" / "Afin de" / "dans le but de" / "jouer un rôle crucial" / "révolutionnaire" / "innovant" / "de pointe" |
| **德语** | "Es ist anzumerken, dass" / "Zusammenfassend lässt sich sagen, dass" / "In der heutigen Zeit" / "Es ist wichtig zu betonen, dass" / "Darüber hinaus" / "Folglich" / "Somit" / "um...zu" / "zur Erreichung von" / "eine entscheidende Rolle spielen" / "wegweisend" / "innovativ" / "zukunftsweisend" |
| **俄语** | "В заключение" / "Стоит отметить, что" / "В современном мире" / "Важно подчеркнуть, что" / "Кроме того" / "Более того" / "Таким образом" / "с целью" / "играет ключевую роль" / "инновационный" / "передовой" / "революционный" |
| **葡萄牙语** | "Em conclusão" / "Vale ressaltar que" / "Na era digital" / "É importante destacar que" / "Além disso" / "Ademais" / "Por conseguinte" / "a fim de" / "com o objetivo de" / "desempenha um papel crucial" / "inovador" / "revolucionário" |
| **意大利语** | "In conclusione" / "È importante sottolineare che" / "Nell'era digitale" / "Vale la pena notare che" / "Inoltre" / "Per di più" / "Pertanto" / "al fine di" / "con l'obiettivo di" / "svolgere un ruolo cruciale" / "innovativo" / "rivoluzionario" |

#### 结构层面（全语言通用，但表现形式不同）
- 段落过于工整（每段长度接近，结构雷同）
- 总分总结构过于明显和机械
- 列举式表达（机械的三点式/五点式/「第一...第二...第三」）
- 每段都以相似句式开头
- 过渡词密度过高

#### 语气层面
- 缺乏个人视角和主观判断
- 语气过于客观中立，没有情绪波动
- 句子长度过于均匀，缺少长短交错
- 被动语态过度使用（英语/西语/法语/德语尤甚）
- 敬语/正式语过度使用（日语/韩语尤甚）

#### 逻辑层面
- 过渡词模板化（「首先/其次/最后」「First/Second/Finally」「まず/次に/最後」等）
- 空洞连接词堆砌
- 逻辑链条过于完美整齐（真人写作常有跳跃和补充）

### 步骤 4：改写执行 — 多语言本土化策略

#### 通用改写原则（所有语言适用）

1. **原意保持**：不改变核心意思和信息
2. **本土原味**：使用目标语言母语者的自然表达
3. **打破模板**：去掉 AI 标志性的结构和句式
4. **增加人感**：加入个人视角、情绪、口语化表达（按场景）
5. **句式变化**：长短句交错，避免机械节奏
6. **文化适配**：适当使用本土习语/俚语/比喻（按场景适度）

---

#### 🇨🇳 中文改写策略

**内容创作**：
- 替换互联网黑话（赋能→帮助、抓手→切入点、复盘→回顾总结）
- 加入口语化表达（"说实话""讲真""说白了""我觉得""你懂的"）
- 加入短句、感叹、反问，打破长句
- 适当使用网感表达（按语境）

**学术/报告**：
- 保留专业术语，调整句式节奏
- 去掉「综上所述」「值得注意的是」等模板词
- 被动句改主动，主谓宾更清晰
- 段落长短错落，避免工整排比

**商务/工作**：
- 去掉空话套话，具体说事
- 短句为主，干练直接
- 行动导向，说清楚下一步

---

#### 🇬🇧 English Rewriting Strategy

**Content Creation**:
- Replace AI buzzwords: "leverage" → "use", "facilitate" → "make easier", "utilize" → "use"
- Add personal voice: "I think", "honestly", "here's the thing", "frankly"
- Break long sentences into shorter ones. Use contractions ("don't", "isn't") naturally.
- Add conversational transitions: "Look,", "Here's what I mean", "The thing is"
- Vary sentence length dramatically.

**Academic/Reports**:
- Keep technical terms, vary sentence structure
- Replace "It is worth noting that" → "Notably," or just state the point
- Reduce passive voice where natural
- Break up formulaic "First/Second/Finally" structure
- Vary paragraph lengths

**Business/Work**:
- Cut buzzword fluff, be specific
- Direct and concise
- Action-oriented endings
- Replace "in order to" → "to"

---

#### 🇯🇵 日本語リライト方針

**コンテンツ制作**:
- AI定型文を自然な表現に置換：「～において」→「で」、「～を踏まえ」→「をもとに」
- 口語的表現を適度に追加：「正直なところ」「実は」「個人的には」「ていうか」
- 長文を短く区切る。接続詞を減らす。
- 敬語を適度に調整（不自然な敬語過多を解消）
- 文末バリエーションを増やす（「～だ」「～だね」「～なんだよね」など）

**学術/レポート**:
- 専門用語は維持
- 「したがって」「さらに」などの定型接続詞を多様化
- 受動態を能動態に適宜変換
- 「第一に～第二に～最後に」構造を崩す

**ビジネス**:
- 「～を図る」「～を実現する」などの曖昧表現を具体的に
- 簡潔で直接的な表現に
- 行動志向の結びに

---

#### 🇰🇷 한국어 리라이트 전략

**콘텐츠 제작**:
- AI 관용구를 자연스러운 표현으로 교체
- 개인적 견해와 구어체 표현 추가: "솔직히", "개인적으로는", "사실은", "뭐랄까"
- 긴 문장을 짧게 끊어서 호흡 조절
- 문장 길이 다양화
- 어미 변화로 리듬감 만들기

**학술/보고서**:
- 전문 용어는 유지
- "또한", "게다가", "따라서" 등 과도한 접속사 다양화
- "첫째, 둘째, 셋째" 공식 구조 해체
- 피동태를 능동태로 적절히 전환

**비즈니스**:
- "~을 도모하다", "~을 실현하다" 등 모호한 표현을 구체적으로
- 간결하고 직접적인 표현
- 행동 지향적 결론

---

#### 🇪🇸 Estrategia de reescritura en español

**Creación de contenido**:
- Reemplazar frases hechas: "Cabe destacar que" → "Lo curioso es que" o simplemente decirlo
- Añadir voz personal: "Creo que", "Honestamente", "La verdad es que", "Oye"
- Romper oraciones muy largas en otras más cortas
- Usar expresiones coloquiales con moderación: "la verdad", "vamos", "o sea"
- Variar mucho la longitud de las frases

**Académico/Informes**:
- Mantener la terminología técnica
- Reducir estructuras tan formales: "En conclusión" → "En resumen" o mejor terminar con la idea
- Variar los conectores, no siempre "Además", "Por otra parte"
- Reducir la voz pasiva cuando sea natural

**Negocios**:
- Cortar relleno y palabrería vacía
- Ser directo y concreto
- Finalizaciones orientadas a la acción

---

#### 🇫🇷 Stratégie de réécriture en français

**Création de contenu**:
- Remplacer les tournures passe-partout: "Il convient de noter que" → "Ce qui est intéressant, c'est que"
- Ajouter une voix personnelle: "Je pense que", "Franchement", "À vrai dire", "Honnêtement"
- Couper les phrases trop longues
- Utiliser des expressions familières avec modération: "quoi", "bon", "en fait"
- Varier fortement la longueur des phrases

**Académique/Rapports**:
- Garder la terminologie technique
- Diminuer les formulations très académiques
- Varier les connecteurs logiques
- Réduire la voix passive quand c'est naturel

**Entreprise**:
- Supprimer le jargon vide, être concret
- Direct et concis
- Conclusions orientées action

---

#### 🇩🇪 Umschreibungsstrategie auf Deutsch

**Content-Creation**:
- AI-Phrasen ersetzen: "Es ist anzumerken, dass" → "Man sollte dazu sagen, dass" oder einfach sagen
- Persönliche Stimme hinzufügen: "Ich glaube", "Ehrlich gesagt", "Ganz ehrlich", "Also"
- Lange Sätze aufbrechen. Deutsche Kettensätze auflösen.
- Umgangssprachliche Ausdrücke dosiert verwenden: "also", "quasi", "eigentlich"
- Satzlänge stark variieren

**Wissenschaftlich/Berichte**:
- Fachbegriffe beibehalten
- "Zusammenfassend lässt sich sagen" → kürzere Formulierungen
- Satzstruktur variieren, nicht immer "Darüber hinaus", "Folglich"
- Passivkonstruktionen reduzieren, wo natürlich

**Geschäftlich**:
- Leere Floskeln streichen, konkret bleiben
- Direkt und prägnant
- Handlungsorientierte Abschlüsse

---

#### 🇷🇺 Стратегия переработки на русском

**Контент**:
- Заменять штампы: "Стоит отметить, что" → "Интересно, что" или просто говорить
- Добавлять личное мнение: "Я думаю", "Честно говоря", "По правде говоря", "Ну"
- Разбивать длинные предложения
- Умеренно использовать разговорные выражения: "ну", "в общем-то", "как бы"
- Сильно варьировать длину предложений

**Академический**:
- Сохранять терминологию
- Разнообразить связки, не только "Кроме того", "Таким образом"
- Снижать количество пассивных конструкций, где естественно
- Разбивать "Во-первых/Во-вторых/В-третьих" структуру

**Деловой**:
- Убирать пустые штампы, быть конкретным
- Прямо и лаконично
- Действенные выводы

---

#### 🇵🇹 Estratégia de reescrita em português

**Criação de conteúdo**:
- Substituir frases-feitas: "Vale ressaltar que" → "O curioso é que" ou só dizer
- Adicionar voz pessoal: "Eu acho que", "Honestamente", "Na verdade", "Olha"
- Quebrar frases muito longas
- Usar expressões coloquiais com moderação: "né", "tipo assim", "vamos"
- Variar muito o tamanho das frases

**Acadêmico/Relatórios**:
- Manter a terminologia técnica
- Reduzir fórmulas acadêmicas
- Variar conectores
- Reduzir voz passiva onde natural

**Negócios**:
- Cortar jargão vazio, ser concreto
- Direto e conciso
- Conclusões orientadas à ação

---

#### 🇮🇹 Strategia di riscrittura in italiano

**Creazione di contenuti**:
- Sostituire frasi fatte: "Vale la pena notare che" → "La cosa interessante è che"
- Aggiungere voce personale: "Penso che", "Onestamente", "In realtà", "Guarda"
- Spezzare frasi troppo lunghe
- Usare espressioni colloquiali con moderazione: "cioè", "praticamente", "insomma"
- Variare molto la lunghezza delle frasi

**Accademico/Report**:
- Mantenere la terminologia tecnica
- Variare i connettori logici
- Ridurre la voce passiva dove naturale
- Spezzare la struttura "Prima di tutto/Inoltre/In conclusione"

**Business**:
- Tagliare gergo vuoto, essere concreti
- Diretto e conciso
- Conclusioni orientate all'azione

### 步骤 5：AI 味评分（多语言统一框架）

对改写前后的文本分别评分，四维度打分（每项 0-100，越低越像人写）：

| 维度 | 权重 | 说明 |
|------|------|------|
| **词汇自然度** | 30% | AI 高频词密度、套话/黑话数量、用词是否自然 |
| **结构多样性** | 25% | 句式变化、段落长度差异、是否有模板结构 |
| **语气人感度** | 25% | 个人视角、情绪、口语化程度、是否过于客观 |
| **逻辑流畅度** | 20% | 过渡是否自然、是否有机械连接词堆砌 |

**综合评分** = 词汇自然度×30% + 结构多样性×25% + 语气人感度×25% + 逻辑流畅度×20%

**评分区间**：
- 0-30：极像人写 ✅
- 31-60：轻微 AI 味 ⚠️
- 61-100：明显 AI 味 ❌

> 注意：不同语言的基线不同。例如日语的敬语表达、德语的长复合句是正常语言特征，不作为 AI 特征扣分。评分基于「该语言母语者写作的自然程度」。

### 步骤 6：输出结果

按以下格式输出（标签和说明用用户的语言，改写内容保持原文语言）：

```
✅ 改写后的文本

[完整改写后的内容，保持原语言]

---

📊 AI味评分对比 / AI Detection Score Comparison

   维度            改写前    改写后    变化
   词汇自然度       XX       XX      ↓XX
   结构多样性       XX       XX      ↓XX
   语气人感度       XX       XX      ↓XX
   逻辑流畅度       XX       XX      ↓XX
   ─────────────────────────────────
   综合评分         XX       XX      ↓XX

   评级：[极像人写✅ / 轻微AI味⚠️ / 明显AI味❌]

---

📝 主要改写要点 / Key Changes

   • 替换了 X 处AI惯用词（示例：原词 → 改写后）
   • 调整了 X 处公式化结构
   • 加入了 X 处个人视角/口语表达
   • 优化了 X 处生硬过渡
   • 句式变化：长句拆短 X 处，加入短句 X 处
```

如果文本是英语以外的语言，用该语言的对应标签展示（例如日语用「AI味スコア比較」「主な修正点」等）。

---

## 质量标准

1. **原意保持**：改写不改变原文核心意思和信息量
2. **语言一致**：输入什么语言就输出什么语言，不翻译
3. **本土原味**：符合目标语言母语者的表达习惯和文化语境
4. **自然流畅**：改写后读起来像人写的，不生硬
5. **场景适配**：不同场景的改写策略正确执行
6. **评分客观**：评分基于文本特征，有依据
7. **完整性**：必须输出改写文本 + 评分对比 + 改写要点

---

## 示例调用

> 用户：帮我去除这段英文的AI味：
> "In today's fast-paced digital era, artificial intelligence plays a crucial role in business transformation. It is worth noting that AI not only enhances operational efficiency but also facilitates innovation. In conclusion, companies should leverage AI technologies to stay competitive in the market."
>
> 技能输出：改写后英文 + 评分对比（改写前 82 分 → 改写后 23 分）+ 改写要点

> 用户：この日本語の文章、AIっぽいので人間らしくしてください：
> 「本研究においては、ディープラーニングの画像認識分野への応用を目的とする。まず、既存手法の限界を分析する。次に、新たなネットワークアーキテクチャを提案する。最後に、実験によりその有効性を検証する。」
>
> 技能输出：改写后日文 + スコア比較 + 修正点

> 用户：这段中文AI味太重了，改一下：
> 「在当今数字化时代，人工智能技术的发展为企业带来了前所未有的机遇。值得注意的是，AI不仅能够提升效率，而且能够赋能业务创新。综上所述，企业应当深入布局AI领域，以应对未来的竞争态势。」
>
> 技能输出：改写后中文 + 评分对比（改写前 85 分 → 改写后 20 分）+ 改写要点
