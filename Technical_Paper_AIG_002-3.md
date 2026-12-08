# AI Guardian AIG-002-3

## Retrieval-Augmented Generation and Vector Databases — Connecting AI to Trusted Knowledge Without Opening the Door to Leaks and Poisoned Documents

### Summary Digest
A language model knows only what it learned during training, which can be months or years out of date. Retrieval-augmented generation, usually called RAG, solves this by letting the model look up relevant documents before it answers.

Banks, phone carriers, and security teams use RAG to give AI assistants current fraud procedures, police warnings, and threat reports, which matters when criminals change tactics quickly. In Japan, police impersonation scams caused about 100.5 billion yen in losses in 2025, and new variations appear faster than any model can be retrained.

RAG also introduces new risks. The OWASP Top 10 for LLM Applications added vector and embedding weaknesses to its list, and an industry survey of 750 executives and technical leaders in April 2026 found that 54% of organizations had experienced or suspected an AI agent security or data privacy incident in the past year. A retrieval system that ignores permissions can hand confidential documents to the wrong person, and a document store that anyone can edit can be used to plant false information or hidden instructions.

This paper, prepared while studying for ISC2's new AI security certification, applies CISSP Domains 2 and 5 and AI security Domain 1 (topic 1.2, generative AI architectures including retrieval) to RAG and vector databases. It explains how retrieval works, why guardian AI benefits from it, and how to keep the document library trustworthy.

---
### 1. How RAG Works
Look Up First, Then Answer:

* **Documents Are Split and Turned Into Embeddings**: Policies, manuals, and reports are divided into small chunks, and each chunk is converted into an embedding, as described in AIG-002-1.
* **A Vector Database Finds Similar Meaning**: When a question arrives, it is also converted into an embedding, and a vector database returns the chunks whose meaning is closest to the question.
* **The Model Answers Using Retrieved Text**: The retrieved chunks are added to the prompt, introduced in AIG-002-2, so the answer can reflect current, organization-specific information and point to its sources.

### 2. Why Guardian AI Uses RAG
Current Knowledge for Defenders:

* **Fresh Information Without Retraining**: New scam patterns, police warnings, and internal procedures can be added to the document store the same day, which is faster and cheaper than retraining or fine-tuning a model.
* **Answers With Sources**: Because RAG can show which documents it used, analysts and customer support staff can check the original text before acting on the answer.
* **Fewer Made-Up Answers, Not Zero**: Retrieval reduces but does not eliminate false answers, because the model may still misread or ignore the documents it was given, a limit studied in AIG-003-1.

### 3. Risks Inside the Library
Access, Poisoning, and Leakage:

* **Retrieval Can Bypass Permissions**: If the vector database ignores who is asking, an assistant may show a customer or junior employee documents they should never see, so access controls must follow the data into retrieval.
* **Poisoned Documents Become Poisoned Answers**: An attacker who can add or edit documents in the store can plant false information or hidden instructions, a form of indirect prompt injection discussed in AIG-002-2 and in the US NIST AI 100-2e2025, but labeling standards such as C2PA Content Credentials, supported by more than 500 member organizations in 2026, are beginning to let systems check where content came from, though most documents still carry no such label.
* **Proposed Retrieval Security Rule**: Every document in the retrieval store has an owner, a classification, and a recorded source; retrieval checks the requester's permissions before returning any chunk; new documents are reviewed before they are indexed; and embeddings of confidential data are encrypted and protected like the original files.

### 4. People Who Curate Trusted Knowledge
Librarians for the AI Era:

* **Data Owners and Knowledge Curators**: People who decide which documents AI may use and who keep those documents accurate become essential as RAG spreads into banks, hospitals, and public services.
* **A Natural Entry Point for Newcomers**: Reviewing documents, labeling sensitivity, and checking sources are tasks beginners can learn quickly with guidance, so employers who train newcomers here build careful future reviewers instead of relying only on a few experienced staff.
* **CISSP and AI Security Work Together**: CISSP Domain 2 covers data ownership and classification, Domain 5 covers access control, and AI security Domain 1 shows how those controls must extend into retrieval systems.

### 5. Conclusion
RAG gives generative AI access to current, trusted knowledge, but the document store becomes a new asset that attackers may try to read or poison.

The AI of the future should answer from sources it can show and that people can check, and it must never quietly mix untrusted or forbidden documents into its answers. Understanding how documents become embeddings and how retrieval works, applying permissions to every search, giving every document an owner and a review, and showing sources to users keep guardian AI grounded in information people can trust.

---
# AIガーディアン AIG-002-3

## 検索で補う生成（RAG）とベクトルデータベース — 情報もれと汚された文書への扉を開かずに、AIを信頼できる知識につなぐ

### サマリー・ダイジェスト
言語モデルが知っているのは、学習のときに学んだことだけで、それは何か月も何年も古いことがあります。検索で補う生成、ふつうRAGと呼ばれるしくみは、モデルが答える前に関係のある文書を調べられるようにすることで、この問題を解きます。

銀行、電話会社、セキュリティのチームは、RAGを使って、AIのアシスタントに最新の詐欺への手順、警察の注意、脅威の報告を与えます。犯罪者がすばやく手口を変えるとき、これは大切です。日本では、ニセ警察詐欺が2025年に約1005億円の被害を出し、新しい手口の変化は、どんなモデルを学び直させるよりも速く現れます。

RAGは新しいリスクももたらします。OWASPのLLMアプリケーションのトップ10は、ベクトルと埋め込みの弱点をリストに加え、2026年4月に750人の経営者と技術のリーダーに行われた業界の調査は、組織の54%が、この1年にAIエージェントのセキュリティまたはデータのプライバシーの事案を経験したか、その疑いがあったことを示しました。権限を無視する検索のシステムは、秘密の文書をまちがった人に渡してしまうことがあり、だれでも書きかえられる文書の置き場は、まちがった情報やかくれた指示をしこむのに使われることがあります。

本論文は、ISC2の新しいAIセキュリティ認定に向けて勉強しながらまとめたもので、CISSPのドメイン2と5、そしてAIセキュリティのドメイン1（項目1.2、検索をふくむ生成AIのしくみ）を、RAGとベクトルデータベースに適用します。検索がどう働くか、守るAIがなぜそれで得をするか、そして文書の書庫をどう信頼できるものに保つかを説明します。

---
### 1. RAGはどう働くか
先に調べてから答える:

* **文書は分けられ、埋め込みに変えられる**: 方針、手引き、報告書は小さなかたまりに分けられ、AIG-002-1で述べたように、それぞれのかたまりが埋め込みに変えられます。
* **ベクトルデータベースは似た意味を見つける**: 質問が来ると、それも埋め込みに変えられ、ベクトルデータベースは、意味が質問にいちばん近いかたまりを返します。
* **モデルは検索された文章を使って答える**: 検索されたかたまりは、AIG-002-2で紹介したプロンプトに加えられます。そのため答えは、最新の、その組織に合った情報を反映し、情報源を示すことができます。

### 2. 守るAIがRAGを使う理由
守り手のための最新の知識:

* **学び直しなしの新しい情報**: 新しい詐欺の型、警察の注意、組織の中の手順を、その日のうちに文書の置き場に加えられます。これは、モデルを学び直させたり追加の学習をさせたりするより、速くて安上がりです。
* **情報源つきの答え**: RAGはどの文書を使ったかを示せるため、分析者や客の窓口の職員は、答えにもとづいて動く前に、元の文章を確かめられます。
* **作り話の答えは減るが、ゼロではない**: モデルは与えられた文書を読みまちがえたり無視したりすることがあるため、検索はまちがった答えを減らしますが、なくしはしません。この限界はAIG-003-1で学びます。

### 3. 書庫の中のリスク
アクセス、汚染、漏えい:

* **検索が権限をすりぬけることがある**: ベクトルデータベースがだれがたずねているかを無視すると、アシスタントは、客や新人の職員に、決して見るべきでない文書を見せてしまうことがあります。だから、アクセスの管理は、データについて検索の中まで届かなければなりません。
* **汚された文書は汚された答えになる**: 置き場の文書を加えたり書きかえたりできる攻撃者は、まちがった情報やかくれた指示をしこむことができます。これは、AIG-002-2とアメリカ国立標準技術研究所のNIST AI 100-2e2025で述べた、間接のプロンプト・インジェクションの一つの形です。それでも、2026年に500をこえる会員の組織が支えるC2PAのコンテンツ・クレデンシャルのような表示の標準によって、中身がどこから来たかをシステムが確かめられるようになり始めています。ただし、ほとんどの文書には、まだそのような印がありません。
* **検索のセキュリティの規則（提案）**: 検索の置き場のすべての文書には、持ち主、分類、記録された出どころがあります。検索は、どのかたまりを返す前にも、たずねる人の権限を確かめます。新しい文書は、検索の索引に加える前に確かめられます。そして、秘密のデータの埋め込みは暗号化され、元のファイルと同じように守られます。

### 4. 信頼できる知識を整える人々
AIの時代の司書:

* **データの持ち主と知識の整理係**: AIが使ってよい文書を決め、その文書を正確に保つ人は、RAGが銀行、病院、公共のサービスに広がるにつれて、欠かせない存在になります。
* **新しく来た人の自然な入口**: 文書を確かめ、大切さの度合いを書き、出どころを調べることは、初心者が指導を受ければすぐに学べる仕事です。だから、ここで新しく来た人を育てる雇い主は、少数の経験者だけに頼るのではなく、ていねいな未来の確認者を育てます。
* **CISSPとAIセキュリティは一緒に働く**: CISSPのドメイン2はデータの持ち主と分類を、ドメイン5はアクセスの管理を扱い、AIセキュリティのドメイン1は、それらの管理策が検索のシステムの中までどう広がらなければならないかを示します。

### 5. 結論
RAGは、生成AIに最新の信頼できる知識への道を与えますが、文書の置き場は、攻撃者が読もうとしたり汚そうとしたりする新しい資産になります。

未来のAIは、示すことができ、人が確かめられる情報源から答えるものであるべきです。信頼できない文書や見てはいけない文書を、だまって答えにまぜてはなりません。文書がどう埋め込みになり、検索がどう働くかを理解し、すべての検索に権限をあてはめ、すべての文書に持ち主と確認を付け、利用者に情報源を示すことが、守るAIを、人が信頼できる情報にしっかりつなぎとめます。
