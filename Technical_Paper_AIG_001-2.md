# AI Guardian AIG-001-2

## How Machines Learn — Supervised, Unsupervised, and Reinforcement Learning Through the Eyes of a Fraud Defender

### Summary Digest
Machine learning is the part of AI in which systems improve by learning from data rather than by following rules written line by line.

Three main approaches matter to security. In supervised learning, a model learns from labeled examples, such as past transactions marked as fraud or not fraud. In unsupervised learning, a model finds structure in unlabeled data, which helps it spot unusual behavior no one has seen before. In reinforcement learning, a system learns by trying actions and receiving rewards or penalties.

Fraud defense uses all three. Japan's 2025 special fraud statistics show why learning from new data matters: police impersonation scams, a method that grew sharply from the second half of 2024, reached 11,014 cases in 2025, a shift that fixed rules written for older scams would have struggled to catch. Payment industry research in 2026 found that organizations using AI for fraud prevention for more than five years report saving about $4.3 million in lost revenue, almost double the average of $2.2 million.

This paper, prepared while studying for ISC2's new AI security certification, applies CISSP Domains 7 and 8 and AI security Domain 1 (topic 1.1, machine learning paradigms) to how machines learn. It explains the three learning approaches, the difference between training and use, and why people must guide what machines learn.

---
### 1. Three Ways Machines Learn
Learning With Labels, Without Labels, and by Trial:

* **Supervised Learning Learns From Answers**: A model studies many examples that people have already labeled, such as phishing and legitimate emails, and learns to label new examples, much like studying with an answer key.
* **Unsupervised Learning Finds Hidden Patterns**: Without labels, a model groups similar behavior together and highlights outliers, which helps detect new fraud schemes and unusual account activity.
* **Reinforcement Learning Learns by Reward**: A system tries actions and adjusts based on feedback, an approach used in some AI agents and adaptive defenses, introduced further in AIG-002-5.

### 2. Training and Inference
Learning Time and Working Time:

* **Training Builds the Model**: During training, the system adjusts its internal numbers, called weights, until its predictions match the training data well, as explained in AIG-001-3.
* **Inference Uses the Model**: After training, the model is used on new data, such as scoring a live payment, which is called inference and must work quickly and reliably.
* **Overfitting and Drift Cause Mistakes**: A model that memorizes its training data too closely fails on new cases, and a model trained on old patterns loses accuracy as criminals change tactics, as discussed in AIG-003-1.

### 3. When Learning Itself Is Attacked
Guarding What Machines Learn From:

* **Training Can Teach Bad Lessons or Good Ones**: If attackers insert mislabeled examples, a fraud model may learn to approve fraud, an attack called data poisoning introduced in AIG-004-2, but training can also teach models to refuse harmful requests, and the UK AI Security Institute found in December 2025 that one model needed 40 times more expert effort to break than another released six months earlier, though none was unbreakable.
* **Criminals Probe Models to Learn Their Limits**: By testing many small transactions, criminals may learn what a model allows and design scams that stay under its thresholds, consistent with evasion attacks in the US NIST AI 100-2e2025.
* **Proposed Learning Oversight Rule**: AI may learn from new fraud data to keep pace with criminals, but training data sources, labeling processes, and approval of retrained models are controlled by accountable human owners, and every new model is tested against known fraud cases before it replaces the previous one.

### 4. People Who Teach and Check the Machines
Human Knowledge Shapes Every Model:

* **Fraud Analysts Provide the Labels**: Experienced analysts who confirm which cases are truly fraud create the knowledge that supervised models learn from.
* **Entry-Level Roles Must Stay Open**: Reviewing and labeling fraud cases is ideal work for newcomers learning AI, so removing these roles to save training costs would cut off the path by which future experts gain their experience.
* **CISSP and AI Security Work Together**: CISSP Domain 7 covers monitoring and investigations, Domain 8 covers secure development, and AI security Domain 1 explains the learning methods that connect them.

### 5. Conclusion
Machines learn through labels, hidden patterns, and rewards, and each approach helps defenders stop fraud that fixed rules would miss.

The AI of the future should learn only from data and labels that people can trace and approve, and it must never learn harmful lessons that no one notices. Understanding supervised, unsupervised, and reinforcement learning, separating training from inference, watching for overfitting and drift, protecting labels and training data, testing new models before use, and relying on skilled analysts to guide learning keep machine learning working for people.

---
# AIガーディアン AIG-001-2

## 機械はどう学ぶか — 詐欺の守り手の目で見る、教師あり学習、教師なし学習、強化学習

### サマリー・ダイジェスト
機械学習とは、システムが一行ずつ書かれたルールに従うのではなく、データから学ぶことでよくなっていくAIの部分です。

セキュリティにとって大切な、3つの主なやり方があります。教師あり学習では、モデルは、過去の取引に「詐欺」か「詐欺でない」かの印をつけたような、ラベルのついた例から学びます。教師なし学習では、モデルはラベルのないデータの中に構造を見つけ、これまで誰も見たことのない普段と違うふるまいに気づくのを助けます。強化学習では、システムは行動を試し、ほうびや罰を受けることで学びます。

詐欺の守りは3つすべてを使います。日本の2025年の特殊詐欺の統計は、新しいデータから学ぶことがなぜ大切かを示しています。2024年の後半から急に増えたニセ警察詐欺は、2025年に11,014件に達し、古い詐欺のために書かれた決まったルールでは、とらえるのが難しかったであろう変化でした。2026年の決済業界の研究は、詐欺の防止にAIを5年を超えて使っている組織が、失われる売り上げで約430万ドルを節約したと報告しており、平均の220万ドルのほぼ2倍であることを示しました。

本論文は、ISC2の新しいAIセキュリティ認定に向けて勉強しながらまとめたもので、CISSPのドメイン7と8、そしてAIセキュリティのドメイン1（項目1.1、機械学習のやり方）を、機械がどう学ぶかに適用します。3つの学び方、学習と利用の違いを説明し、機械が何を学ぶかを人が導かなければならない理由を示します。

---
### 1. 機械が学ぶ3つのやり方
ラベルつき、ラベルなし、そして試すことで学ぶ:

* **教師あり学習は答えから学ぶ**: モデルは、フィッシングと正しいメールのように、人がすでにラベルをつけた多くの例を学び、新しい例にラベルをつけることを覚えます。答えの一覧を見ながら勉強するのに似ています。
* **教師なし学習は隠れた型を見つける**: ラベルがなくても、モデルは似たふるまいをまとめ、はずれたものを目立たせ、新しい詐欺の手口や普段と違う口座の動きを見つけるのを助けます。
* **強化学習はほうびで学ぶ**: システムは行動を試し、反応にもとづいて調整します。AIG-002-5でさらに紹介するように、これは一部のAIのエージェントと、合わせて変わる守りで使われるやり方です。

### 2. 学習と推論
学ぶ時間と、働く時間:

* **学習がモデルを作る**: AIG-001-3で説明するように、学習の間、システムは、予測が学習のデータとよく合うまで、「重み」と呼ばれる内側の数字を調整します。
* **推論がモデルを使う**: 学習のあと、モデルは、その場の支払いに点数をつけるといった新しいデータに使われます。これは推論と呼ばれ、速く、頼れるように働かなければなりません。
* **過学習とずれが間違いを生む**: AIG-003-1で述べるように、学習のデータをあまりに細かく覚えすぎたモデルは新しい事例で失敗し、古い型で学んだモデルは、犯罪者が手口を変えるにつれて正確さを失います。

### 3. 学ぶことそのものが攻撃されるとき
機械が学ぶもとを守る:

* **学習は悪い教訓も、よい教訓も教えうる**: AIG-004-2で紹介するように、攻撃者がラベルを誤った例を混ぜると、詐欺のモデルは詐欺を通すことを学ぶかもしれません。これはデータの汚染と呼ばれる攻撃です。一方で、学習は、害のある依頼を断ることをモデルに教えることもできます。イギリスのAIセキュリティ研究所は2025年12月、あるモデルの守りを破るのに、その6か月前に出たモデルより40倍の手間が専門家にかかったと報告しました。ただし、破れないモデルはありませんでした。
* **犯罪者はモデルを探って限界を知る**: 小さな取引をたくさん試すことで、犯罪者はモデルが何を通すかを知り、そのしきい値の下にとどまる詐欺を考えるかもしれません。これはアメリカ国立標準技術研究所のNIST AI 100-2e2025の回避の攻撃と同じ趣旨です。
* **学びの監督の規則（提案）**: AIは犯罪者についていくために新しい詐欺のデータから学んでかまいません。しかし、学習のデータの出どころ、ラベルをつける手順、学び直したモデルの承認は、説明責任のある人の受け持ち手が管理し、すべての新しいモデルは、前のモデルと入れ替わる前に、知られている詐欺の事例で試されます。

### 4. 機械に教え、確かめる人々
人の知識がすべてのモデルを形づくる:

* **詐欺の分析者がラベルを与える**: どの事例が本当に詐欺かを確かめる経験のある分析者が、教師ありのモデルが学ぶ知識を生み出します。
* **初級の役割を閉ざしてはならない**: 詐欺の事例を確かめてラベルをつける仕事は、AIを学ぶ新しく来た人にぴったりの仕事であり、育成の費用を節約するためにこの役割をなくせば、未来の専門家が経験を積む道を断つことになります。
* **CISSPとAIセキュリティは一緒に働く**: CISSPのドメイン7は監視と調査を、ドメイン8は安全な開発を扱い、AIセキュリティのドメイン1は、それらをつなぐ学びのやり方を説明します。

### 5. 結論
機械は、ラベル、隠れた型、ほうびを通じて学び、それぞれのやり方が、決まったルールなら見逃す詐欺を守り手が止めるのを助けます。

未来のAIは、人がたどれて承認できるデータとラベルだけから学ぶものであるべきです。だれも気づかないうちに、害のある教訓を学んではなりません。教師あり学習、教師なし学習、強化学習を理解し、学習と推論を分け、過学習とずれに気をつけ、ラベルと学習のデータを守り、使う前に新しいモデルを試し、学びを導く熟練した分析者に頼ることで、機械学習は人のために働き続けます。
