# AI Guardian AIG-001-1

## Types of AI and the AI Ecosystem — Knowing Which Kind of AI You Are Protecting and Who Is Responsible for It

### Summary Digest
The word AI covers many different technologies, and security decisions depend on knowing which one is in use. Some systems follow rules written by experts, some learn to classify or predict from data, and some generate new text, images, or audio. Each type fails in different ways and attracts different attacks.

The US FBI's 2025 Internet Crime Report illustrates the difference: criminals now use generative AI to create fake profiles, voice clones, and videos, while the report notes that AI-enabled synthetic content is becoming increasingly difficult to detect and easier to make. Meanwhile, defenders rely mostly on predictive AI that scores transactions or messages for risk.

Around every AI system sits an ecosystem of data sources, model providers, cloud and hardware suppliers, application builders, and users, and each party carries part of the security responsibility.

This paper, prepared while studying for ISC2's new AI security certification, applies CISSP Domains 1 and 3 and AI security Domain 1 (topic 1.1, AI types and the AI ecosystem) to understanding types of AI. It describes the main categories of AI, the parts of the AI ecosystem, and why people must decide how each type is used.

---
### 1. Main Types of AI
Different Tools for Different Jobs:

* **Rule-Based Systems**: Expert-written rules, such as blocking a payment over a set amount to a new recipient, are easy to explain but miss new fraud patterns that no one has written a rule for.
* **Predictive AI**: Machine learning models classify or score things, such as whether a message is phishing or a payment is fraudulent, using patterns learned from past examples, as explained in AIG-001-2.
* **Generative AI**: Models that produce new content, such as chat assistants and voice or image generators, power both helpful tools and convincing scams, as introduced in AIG-002.

### 2. Narrow AI and the Idea of General AI
Today's Systems Are Specialists:

* **Narrow AI Does One Job Well**: Almost all deployed AI is narrow, designed for a specific task such as detecting card fraud or translating text, and it can fail badly outside that task.
* **General Purpose Models Are Broader but Not Human**: Large language models can perform many tasks, but they still lack human understanding and can produce false information confidently, as discussed in AIG-003-1.
* **Security Depends on the Type**: Protecting a fraud scoring model focuses on data and accuracy, while protecting a general assistant also requires controlling what it can say and do, consistent with AIG-003-5.

### 3. The AI Ecosystem and Shared Responsibility
Many Parties, Many Duties:

* **Who Is in the Ecosystem**: Data providers, model developers, cloud and hardware suppliers, application builders, operators, and end users each influence how secure an AI system is, connecting to supply chain risk in AIG-006-4.
* **Weak Links Anywhere Create Risk**: A poisoned dataset, a compromised model download, or a misconfigured cloud service can undermine the whole system, consistent with the US NIST AI 100-2e2025, but shared guidance is growing, such as the preliminary draft Cyber AI Profile released by NIST in December 2025 to help organizations bring AI into their existing cybersecurity programs, although it was still a draft.
* **Proposed AI Inventory Rule**: Organizations record every AI system they use, its type, its suppliers, the data it uses, and its human owner, so that responsibility for each part of the ecosystem is clear and decisions about risk are made by accountable people.

### 4. People Who Map the AI Landscape
Knowing the System Is the First Defense:

* **Security Architects Classify AI Systems**: Professionals who can tell rule-based, predictive, and generative systems apart choose the right controls for each.
* **Employers Who Train Beginners Build the Future**: Organizations that give newcomers the chance to learn AI types and ecosystems on the job grow the experienced professionals every employer will need, instead of competing for a shrinking pool of experts.
* **CISSP and AI Security Work Together**: CISSP Domain 1 covers asset inventories and responsibility, Domain 3 covers system architecture, and AI security Domain 1 explains the AI types and ecosystem that those skills now protect.

### 5. Conclusion
Knowing which type of AI is in use and who supplies each part of it is the starting point for protecting any AI system.

The AI of the future should come with a clear record of what type it is, who built each part, and who is responsible for it, and it must never become a system whose owner no one can name. Distinguishing rule-based, predictive, and generative AI, mapping the ecosystem, recording each system with a human owner, and building professionals who understand the AI landscape create a clear foundation for that future.

---
# AIガーディアン AIG-001-1

## AIの種類とAIをとりまく仕組み — 守っているのがどんな種類のAIで、誰がそれに責任を持つのかを知る

### サマリー・ダイジェスト
AIという言葉は多くの違う技術を含み、セキュリティの決定は、どれが使われているかを知ることにかかっています。専門家が書いたルールに従うシステムもあれば、データから分類や予測を学ぶシステムも、新しい文章、画像、音声を生み出すシステムもあります。それぞれの種類は違うやり方で失敗し、違う攻撃を引き寄せます。

アメリカのFBIの2025年インターネット犯罪報告書は、その違いをよく示しています。犯罪者は今、生成AIを使って偽のプロフィール、声のまね、動画を作っており、報告書は、AIで作られた合成の中身がますます見抜きにくく、作りやすくなっていると述べています。一方で、守り手は主に、取引やメッセージのリスクに点数をつける予測のAIに頼っています。

すべてのAIシステムのまわりには、データの提供元、モデルの提供者、クラウドとハードウェアの供給者、アプリケーションを作る人、利用者からなる仕組みがあり、それぞれがセキュリティの責任の一部を担っています。

本論文は、ISC2の新しいAIセキュリティ認定に向けて勉強しながらまとめたもので、CISSPのドメイン1と3、そしてAIセキュリティのドメイン1（項目1.1、AIの種類とAIをとりまく仕組み）を、AIの種類の理解に適用します。AIの主な分類、AIをとりまく仕組みの部分を説明し、それぞれの種類がどう使われるかを人が決めなければならない理由を示します。

---
### 1. AIの主な種類
違う仕事のための違う道具:

* **ルールにもとづくシステム**: 新しい受取人への決まった金額を超える支払いを止める、といった専門家が書いたルールは説明しやすいですが、誰もルールを書いていない新しい詐欺の型を見逃します。
* **予測のAI**: AIG-001-2で説明するように、機械学習のモデルは、過去の例から学んだ型を使い、メッセージがフィッシングかどうか、支払いが詐欺かどうかといったことを分類したり点数をつけたりします。
* **生成AI**: AIG-002で紹介するように、会話のアシスタントや声や画像の生成の道具のような、新しい中身を生み出すモデルは、役に立つ道具ともっともらしい詐欺の両方を動かしています。

### 2. 特化型のAIと、汎用のAIという考え
今のシステムは専門家:

* **特化型のAIはひとつの仕事をうまくこなす**: 使われているAIのほとんどすべては特化型で、カードの詐欺を見つけたり文章を翻訳したりといった特定の仕事のために設計されており、その仕事の外ではひどく失敗することがあります。
* **汎用のモデルは幅広いが人ではない**: AIG-003-1で述べるように、大規模な言語モデルは多くの仕事をこなせますが、それでも人のような理解を欠いており、自信をもって間違った情報を出すことがあります。
* **セキュリティは種類によって変わる**: AIG-003-5と同じように、詐欺の点数をつけるモデルを守ることはデータと正確さに重点を置きますが、汎用のアシスタントを守るには、それが何を言い何をできるかを管理することも要ります。

### 3. AIをとりまく仕組みと、分かち合う責任
多くの関係者と、多くの務め:

* **仕組みの中に誰がいるか**: AIG-006-4の供給網のリスクにつながるように、データの提供元、モデルの開発者、クラウドとハードウェアの供給者、アプリケーションを作る人、運用者、最後の利用者が、それぞれAIシステムの安全さに影響します。
* **どこかの弱いところがリスクを生む**: 汚されたデータの集まり、侵害されたモデルのダウンロード、設定を誤ったクラウドのサービスは、システム全体を損なうことがあります。これはアメリカ国立標準技術研究所のNIST AI 100-2e2025と同じ趣旨です。それでも、共有の手引きは増えています。たとえばNISTは2025年12月、組織が今あるサイバーセキュリティの取り組みの中にAIを入れるのを助ける「サイバーAIプロファイル」の最初の案を公表しました。ただし、まだ案の段階でした。
* **AIの一覧の規則（提案）**: 組織は、使うすべてのAIシステムについて、その種類、供給者、使うデータ、人の受け持ち手を記録し、仕組みのそれぞれの部分への責任をはっきりさせ、リスクについての決定を説明責任のある人が行うようにします。

### 4. AIの全体像を描く人々
システムを知ることが最初の守り:

* **セキュリティの設計者がAIシステムを分類する**: ルールにもとづくもの、予測のもの、生成のものを見分けられる専門家は、それぞれに合った管理策を選びます。
* **初心者を育てる雇い主が未来を築く**: 新しく来た人に、仕事の中でAIの種類と仕組みを学ぶ機会を与える組織は、減り続ける専門家を取り合う代わりに、どの雇い主も必要とする経験のある専門家を育てます。
* **CISSPとAIセキュリティは一緒に働く**: CISSPのドメイン1は資産の一覧と責任を、ドメイン3はシステムの設計を扱い、AIセキュリティのドメイン1は、それらの技能が今守るAIの種類と仕組みを説明します。

### 5. 結論
どんな種類のAIが使われ、誰がそのそれぞれの部分を供給しているかを知ることが、どんなAIシステムを守るにも出発点になります。

未来のAIは、どんな種類なのか、それぞれの部分をだれが作ったのか、だれが責任を持つのかが、はっきり記録されたものであるべきです。持ち主の名前をだれも言えないシステムになってはなりません。ルールにもとづくAI、予測のAI、生成AIを見分け、AIをとりまく仕組みを図にし、それぞれのシステムを人の受け持ち手とともに記録し、AIの全体像を理解する専門家を育てることが、その未来へのはっきりした土台になります。
