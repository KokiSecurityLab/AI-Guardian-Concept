# AI Guardian AIG-002-1

## Tokens, Embeddings, and Language Models — How Machines Turn Words Into Numbers and Why It Matters for Security

### Summary Digest
Language models do not read words the way people do. They split text into small pieces called tokens, convert those tokens into lists of numbers called embeddings, and use transformer networks, introduced in AIG-001-3, to predict which token should come next.

This matters to defenders. Scam filters at banks and phone carriers can use these number-based representations to recognize a scam message even when criminals change its spelling or wording, while criminals use the same models to write fluent messages in Japanese and English without the grammar mistakes that once exposed fraud.

The US FBI's 2025 Internet Crime Report identified AI-generated scripts, along with voice cloning and deepfakes, as drivers of nearly $900 million in AI-related losses, and Japan's National Police Agency reported record special fraud losses of about 142.3 billion yen in 2025. Because AI output now sounds natural, ISC2 research in July 2026 found that 63% of security professionals spend more time validating what AI produces.

This paper, prepared while studying for ISC2's new AI security certification, applies CISSP Domains 2 and 8 and AI security Domain 1 (topic 1.2, generative AI and its building blocks) to the inner workings of language models. It explains tokens, context windows, embeddings, and prediction, and shows where each creates both protection and risk.

---
### 1. From Words to Tokens
Breaking Language Into Pieces:

* **Tokens Are the Units a Model Reads**: A token may be a whole word, part of a word, or a punctuation mark, and Japanese text is often split differently from English, which affects how much text a model can handle at once.
* **The Context Window Limits What the Model Sees**: A model can consider only a fixed number of tokens at one time, so very long documents may be cut off, and important instructions or evidence can be missed.
* **Token Limits Are Also a Security Control**: Limiting the length of inputs and outputs helps prevent attackers from overloading a service with huge requests, a risk OWASP calls unbounded consumption.

### 2. Embeddings: Meaning as Numbers
Similar Meanings Sit Close Together:

* **An Embedding Is a List of Numbers That Represents Meaning**: Words, sentences, or documents with similar meaning receive similar numbers, so "your account is locked" and "your account has been frozen" appear close together.
* **Guardian AI Uses Embeddings to Catch Variations**: Because embeddings capture meaning rather than exact spelling, a scam filter can recognize a reworded version of a known scam message, consistent with AIG-001-5.
* **Embeddings Can Leak Information**: Research has shown that original text can sometimes be partly reconstructed from embeddings, so stored embeddings of customer data must be protected like the data itself, as discussed in AIG-002-3.

### 3. Language Models in Practice
Prediction Without Understanding:

* **Predicting Text, Learning to Admit Uncertainty**: A language model chooses likely next tokens rather than checking facts, so it can sound sure and still be wrong, but court cases involving AI-generated errors fell from 455 in the first quarter of 2026 to 359 in the third, a decline credited partly to technical improvements, although every remaining error still needs a human check, as AIG-003-1 explains.
* **Criminal Misuse Removes Old Warning Signs**: Fraud messages written with AI may have perfect grammar and a natural tone, so awareness training that teaches people to look only for spelling mistakes is no longer enough, and checking through a separate trusted channel is the stronger habit.
* **Proposed Language Model Data Rule**: Inputs, outputs, and embeddings that contain personal or confidential information are classified and protected at the same level as the source data, and models used to judge customers are evaluated on both Japanese and English samples before use, consistent with the privacy attacks described in the US NIST AI 100-2e2025.

### 4. People Who Understand How Models Read
Language Skills Are Security Skills:

* **Bilingual Defenders Add Value**: People who understand both Japanese and English can test whether scam filters and AI assistants work equally well in both languages, a gap criminals actively look for.
* **Beginners Can Start Here**: Tokens and embeddings are learnable concepts for newcomers, and employers who train entry-level analysts on them build the people who will tune and supervise language-based defenses in the future.
* **CISSP and AI Security Work Together**: CISSP Domain 2 covers data classification and handling, Domain 8 covers secure software, and AI security Domain 1 explains the language model foundations those controls now protect.

### 5. Conclusion
Language models turn words into tokens, tokens into embeddings, and embeddings into predictions, and every step affects how well AI protects people and how easily criminals can misuse it.

The language models of the future should say when they are unsure and show where their facts came from, and they must never be treated as a source of truth that no one checks. Knowing what tokens and context windows are, how embeddings capture meaning and can leak data, why models predict rather than understand, and why language-skilled people must test these systems gives defenders a solid foundation for that future and for the rest of the series.

---
# AIガーディアン AIG-002-1

## トークン、埋め込み、言語モデル — 機械はことばをどう数に変えるか、そしてそれがセキュリティにとって大切な理由

### サマリー・ダイジェスト
言語モデルは、人と同じようにことばを読むわけではありません。文章をトークンと呼ばれる小さなかけらに分け、そのトークンを埋め込みと呼ばれる数の並びに変え、AIG-001-3で紹介したトランスフォーマーのネットワークを使って、次にどのトークンが来るべきかを予測します。

これは守り手にとって大切なことです。銀行や電話会社の詐欺のふるい分けは、犯罪者がつづりや言い回しを変えても、この数にもとづく表し方を使って詐欺のメッセージを見分けることができます。一方で犯罪者は、同じモデルを使って、かつて詐欺を見破る手がかりだった文法のまちがいのない、なめらかなメッセージを日本語と英語で書きます。

アメリカのFBIの2025年のインターネット犯罪報告書は、声のなりすましやディープフェイクとならんで、AIが書いた台本を、AIに関係する約9億ドルの被害の原因として挙げ、日本の警察庁は、2025年の特殊詐欺の被害が約1423億円と過去最悪になったと報告しました。AIの出力が今では自然に聞こえるため、2026年7月のISC2の研究は、セキュリティの専門家の63%が、AIが作るものの確認により多くの時間を使っていることを示しました。

本論文は、ISC2の新しいAIセキュリティ認定に向けて勉強しながらまとめたもので、CISSPのドメイン2と8、そしてAIセキュリティのドメイン1（項目1.2、生成AIとその部品）を、言語モデルの内側のしくみに適用します。トークン、コンテキスト・ウィンドウ、埋め込み、予測を説明し、それぞれがどこで守りとリスクの両方を生むかを示します。

---
### 1. ことばからトークンへ
ことばをかけらに分ける:

* **トークンはモデルが読む単位**: トークンは、ひとつの単語のこともあれば、単語の一部や句読点のこともあります。日本語の文章は英語とちがう分け方をされることが多く、それはモデルが一度に扱える文章の量に影響します。
* **コンテキスト・ウィンドウがモデルの見えるものを限る**: モデルが一度に考えられるトークンの数は決まっているため、とても長い文書は途中で切られ、大切な指示や証拠が見落とされることがあります。
* **トークンの上限もセキュリティの管理策になる**: 入力と出力の長さを限ることは、攻撃者がとても大きな依頼でサービスをあふれさせるのを防ぐ助けになります。これはOWASPが「際限のない消費」と呼ぶリスクです。

### 2. 埋め込み：数としての意味
似た意味は近くにならぶ:

* **埋め込みは意味を表す数の並び**: 似た意味の単語、文、文書は、似た数を与えられます。そのため「あなたの口座はロックされています」と「あなたの口座は凍結されました」は近くにならびます。
* **守るAIは埋め込みを使って言いかえを見つける**: 埋め込みは正確なつづりではなく意味をとらえるため、AIG-001-5と同じように、詐欺のふるい分けは、知られた詐欺のメッセージを言いかえたものも見分けることができます。
* **埋め込みから情報がもれることがある**: 研究によって、埋め込みから元の文章が一部組み立て直せる場合があることが示されています。だから、客のデータの埋め込みを保存するときは、AIG-002-3で述べるように、データそのものと同じように守らなければなりません。

### 3. 実際の言語モデル
理解なき予測:

* **予測するAIが、確かでないことを認め始めている**: 言語モデルは、事実を確かめるのではなく、ありそうな次のトークンを選びます。そのため、自信たっぷりにまちがえることがあります。それでも、AIが生んだまちがいがふくまれる裁判の事例は、2026年の第1四半期の455件から第3四半期の359件へと減り、その一因は技術の改良だとされています。ただし、AIG-003-1で説明するように、残るまちがいには今も人の確認が必要です。
* **犯罪者の悪用は昔の警告のしるしを消す**: AIで書かれた詐欺のメッセージは、文法が完璧で口調も自然なことがあります。だから、つづりのまちがいだけを探すよう教える注意の研修ではもう足りず、別の信頼できる連絡の手段で確かめることが、より強い習慣です。
* **言語モデルのデータの規則（提案）**: 個人や秘密の情報をふくむ入力、出力、埋め込みは、元のデータと同じ水準で分類され守られます。客を判断するのに使うモデルは、使う前に日本語と英語の両方の例で評価されます。これはアメリカ国立標準技術研究所のNIST AI 100-2e2025が述べるプライバシーへの攻撃と同じ趣旨です。

### 4. モデルがどう読むかを理解する人々
ことばの力はセキュリティの力:

* **二つのことばがわかる守り手は価値を加える**: 日本語と英語の両方がわかる人は、詐欺のふるい分けやAIのアシスタントが両方のことばで同じようにうまく働くかを試すことができます。これは犯罪者が進んで探すすきまです。
* **初心者はここから始められる**: トークンと埋め込みは、新しく来た人にも学べる考え方です。初級の分析者にこれを教える雇い主は、未来に、ことばにもとづく守りを調整し監督する人を育てます。
* **CISSPとAIセキュリティは一緒に働く**: CISSPのドメイン2はデータの分類と取り扱いを、ドメイン8は安全なソフトウェアを扱い、AIセキュリティのドメイン1は、それらの管理策が今守っている言語モデルの土台を説明します。

### 5. 結論
言語モデルは、ことばをトークンに、トークンを埋め込みに、埋め込みを予測に変えます。そのひとつひとつが、AIがどれだけよく人を守るか、そして犯罪者がどれだけたやすくそれを悪用できるかに影響します。

未来の言語モデルは、確かでないときにそう言い、事実の出どころを示すものであるべきです。だれも確かめない真実の源としてあつかわれてはなりません。トークンとコンテキスト・ウィンドウとは何か、埋め込みがどう意味をとらえ、どうデータをもらしうるか、なぜモデルは理解ではなく予測をするのか、そしてなぜことばの力を持つ人がこれらのシステムを試さなければならないのかを知ることが、その未来と、このシリーズの残りのための、しっかりした土台を守り手に与えます。
