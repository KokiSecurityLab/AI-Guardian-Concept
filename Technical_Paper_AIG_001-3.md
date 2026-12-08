# AI Guardian AIG-001-3

## Neural Networks and Deep Learning — How Layers of Simple Math Learn to Recognize Faces, Voices, and Fraud

### Summary Digest
Deep learning is the branch of machine learning behind most modern AI, including voice assistants, image recognition, and large language models. It uses neural networks, which are layers of simple mathematical units loosely inspired by brain cells.

Each connection between units has a number called a weight, and training adjusts millions or billions of these weights until the network produces useful answers. Different network designs suit different data: convolutional networks work well with images, and transformer networks, the design behind today's language models, work well with text and audio.

Deep learning powers both sides of the fraud fight. Criminals use deep learning models to create the voice clones and deepfake videos that the US FBI identified as main drivers of AI-enabled scams, which caused about $893 million in reported U.S. losses in 2025. Defenders use deep learning to detect synthetic media, analyze calls and messages, and find patterns across millions of transactions.

This paper, prepared while studying for ISC2's new AI security certification, applies CISSP Domains 2 and 3 and AI security Domain 1 (topic 1.1, deep learning and neural network types) to neural networks. It explains how neural networks work, why their weights are valuable, and why people must remain responsible for what deep learning systems decide.

---
### 1. How a Neural Network Works
Layers That Transform Data Step by Step:

* **Inputs, Hidden Layers, and Outputs**: Data such as the pixels of an image or the features of a payment enters the input layer, passes through hidden layers that detect increasingly complex patterns, and produces an output such as a fraud score.
* **Weights Store What the Network Learned**: Each connection's weight is adjusted during training so that the network's answers improve, and the final set of weights is the model, as introduced in AIG-001-2.
* **Deep Means Many Layers**: Networks with many layers can learn very complex patterns, such as recognizing a specific person's voice, but they need large amounts of data and computing power, as described in AIG-001-4.

### 2. Common Network Types
Matching the Design to the Data:

* **Convolutional Networks for Images and Video**: These networks detect visual features and are used both to create realistic fake images and to detect signs of manipulation in photos and videos, connecting to AIG-004-3.
* **Recurrent Networks for Sequences**: Older designs process data in order, such as a series of transactions, and are still used for some time-based fraud detection.
* **Transformers for Language and More**: Transformer networks use a mechanism called attention to relate every part of the input to every other part, powering modern language models introduced in AIG-002-1.

### 3. Security Concerns Unique to Deep Learning
Powerful but Hard to Explain:

* **Weights Are Valuable Targets**: Stolen weights let attackers copy a model, study its weaknesses, or remove its safety controls, so model files must be protected like sensitive data, as explained further in AIG-007-5, and since 2025 Model Signing version 1.0 from the Open Source Security Foundation has let organizations check that a model's files came from the expected source and were not changed, although a signature cannot stop theft.
* **Small Changes Can Fool Networks**: Carefully crafted changes to an input, invisible to people, can cause a network to make wrong decisions, a class of evasion attacks described in the US NIST AI 100-2e2025.
* **Proposed Deep Learning Accountability Rule**: Deep learning models may flag suspected fraud, synthetic media, or attacks, but because their reasoning is difficult to explain, decisions that block accounts, accuse people of wrongdoing, or deny services are reviewed by trained humans, and model weights are stored with access controls, encryption, and integrity checks.

### 4. People Who Understand Deep Learning Security
Explaining the Unexplainable:

* **Specialists Bridge Math and Security**: Professionals who understand both neural networks and security can find weaknesses before criminals do and explain model behavior to decision-makers.
* **Learning the Basics Is Within Reach**: A newcomer does not need to be a mathematician to understand how layers, weights, and training work, so employers who give motivated beginners time to learn gain capable defenders and keep young people dreaming of careers in AI.
* **CISSP and AI Security Work Together**: CISSP Domain 2 covers protecting valuable assets such as model weights, Domain 3 covers secure system design, and AI security Domain 1 explains the neural network concepts behind modern AI.

### 5. Conclusion
Neural networks learn by adjusting weights across many layers, giving deep learning the power to recognize faces, voices, and fraud patterns, and to fake them.

The deep learning systems of the future should be easier to explain, protected from theft and tampering, and reviewed by people before they affect anyone's life, and they must never make life-changing decisions that no human can question. Understanding layers and weights, matching network types to data, protecting weights, guarding against inputs crafted to fool networks, and building professionals who understand deep learning security help defenders reach that future.

---
# AIガーディアン AIG-001-3

## ニューラルネットワークと深層学習 — 簡単な計算の層が、顔、声、詐欺を見分けることを学ぶしくみ

### サマリー・ダイジェスト
深層学習（ディープラーニング）は、声のアシスタント、画像の認識、大規模な言語モデルを含む、今のほとんどのAIを支える機械学習の分野です。それはニューラルネットワークを使います。ニューラルネットワークとは、脳の細胞をゆるやかに手本にした、簡単な計算の単位が層になったものです。

単位どうしのそれぞれのつながりには「重み」と呼ばれる数字があり、学習は、ネットワークが役に立つ答えを出すまで、何百万、何十億というこの重みを調整します。違うネットワークの設計は違うデータに合っています。畳み込みのネットワークは画像に向いており、今の言語モデルを支える設計であるトランスフォーマーのネットワークは、文章と音声に向いています。

深層学習は、詐欺との戦いの両側を動かしています。犯罪者は深層学習のモデルを使って、アメリカのFBIがAIを使った詐欺の主な原因と見なした声のまねとディープフェイクの動画を作っており、それは2025年にアメリカで約8億9300万ドルの報告された被害を生みました。守り手は深層学習を使って、合成のメディアを見つけ、通話とメッセージを分析し、何百万もの取引にわたる型を見つけます。

本論文は、ISC2の新しいAIセキュリティ認定に向けて勉強しながらまとめたもので、CISSPのドメイン2と3、そしてAIセキュリティのドメイン1（項目1.1、深層学習とニューラルネットワークの種類）を、ニューラルネットワークに適用します。ニューラルネットワークがどう働くか、その重みがなぜ価値があるかを説明し、深層学習のシステムが決めることに人が責任を持ち続けなければならない理由を示します。

---
### 1. ニューラルネットワークがどう働くか
データを一段ずつ変えていく層:

* **入力、隠れた層、出力**: 画像の点や支払いの特徴のようなデータが入力の層に入り、だんだんと複雑な型を見つける隠れた層を通り、詐欺の点数のような出力を生み出します。
* **重みがネットワークの学んだことを収める**: AIG-001-2で紹介したように、それぞれのつながりの重みは、ネットワークの答えがよくなるよう学習の間に調整され、最後の重みの集まりがモデルになります。
* **深いとは層が多いこと**: AIG-001-4で述べるように、層の多いネットワークは、特定の人の声を聞き分けるといったとても複雑な型を学べますが、大量のデータと計算の力が要ります。

### 2. よくあるネットワークの種類
設計をデータに合わせる:

* **画像と動画のための畳み込みのネットワーク**: AIG-004-3につながるように、これらのネットワークは見た目の特徴を見つけ、本物らしい偽の画像を作ることにも、写真や動画の加工の兆しを見つけることにも使われます。
* **順番のあるデータのための再帰のネットワーク**: 古い設計で、取引の並びのようなデータを順番に処理し、今も一部の時間にもとづく詐欺の検知に使われています。
* **言葉などのためのトランスフォーマー**: トランスフォーマーのネットワークは、「注意（アテンション）」と呼ばれる仕組みを使って入力のすべての部分をほかのすべての部分に結びつけ、AIG-002-1で紹介する今の言語モデルを動かしています。

### 3. 深層学習に特有のセキュリティの心配
強力だが、説明しにくい:

* **重みは価値のある標的**: AIG-007-5でさらに説明するように、盗まれた重みは、攻撃者がモデルを写し、その弱点を調べ、安全の管理策を取り除くことを可能にするため、モデルのファイルは機密のデータのように守らなければなりません。また2025年からは、オープンソース・セキュリティ財団のモデル署名のバージョン1.0によって、モデルのファイルが予定どおりの出どころから来て、書きかえられていないことを、組織が確かめられるようになりました。ただし、署名で盗難を止めることはできません。
* **小さな変化がネットワークをだますことがある**: 人には見えない、注意深く作られた入力の変化が、ネットワークに間違った決定をさせることがあり、これはアメリカ国立標準技術研究所のNIST AI 100-2e2025が述べる回避の攻撃の一種です。
* **深層学習の説明責任の規則（提案）**: 深層学習のモデルは、疑わしい詐欺、合成のメディア、攻撃を知らせてかまいません。しかし、その理由づけは説明するのが難しいため、口座を止める、人を不正で責める、サービスを断るといった決定は訓練を受けた人が確かめ、モデルの重みはアクセスの管理、暗号化、完全性の確認とともに保管されます。

### 4. 深層学習のセキュリティを理解する人々
説明しにくいものを説明する:

* **専門家が数学とセキュリティの橋渡しをする**: ニューラルネットワークとセキュリティの両方を理解する専門家は、犯罪者より先に弱点を見つけ、モデルのふるまいを決定する人に説明できます。
* **基本を学ぶことは手の届くところにある**: 新しく来た人は、層、重み、学習がどう働くかを理解するのに数学者である必要はなく、意欲のある初心者に学ぶ時間を与える雇い主は、力のある守り手を得て、若い人がAIの仕事に夢を持ち続けられるようにします。
* **CISSPとAIセキュリティは一緒に働く**: CISSPのドメイン2はモデルの重みのような価値のある資産の保護を、ドメイン3は安全なシステムの設計を扱い、AIセキュリティのドメイン1は、今のAIを支えるニューラルネットワークの考え方を説明します。

### 5. 結論
ニューラルネットワークは多くの層にわたって重みを調整することで学び、深層学習に、顔、声、詐欺の型を見分ける力と、それらを偽る力を与えます。

未来の深層学習のシステムは、もっと説明しやすく、盗難や書きかえから守られ、だれかの生活に影響する前に人が見直すものであるべきです。人がだれも問い直せない、人生を変える決定をしてはなりません。層と重みを理解し、ネットワークの種類をデータに合わせ、重みを守り、ネットワークをだますように作られた入力から守り、深層学習のセキュリティを理解する専門家を育てることが、守り手をその未来へ近づけます。
