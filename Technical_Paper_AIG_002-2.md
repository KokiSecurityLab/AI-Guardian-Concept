# AI Guardian AIG-002-2

## Prompts and Prompt Engineering — Giving AI Clear Instructions and Protecting Those Instructions From Manipulation

### Summary Digest
A prompt is the set of instructions and information given to a generative AI system. Well-designed prompts help guardian AI summarize security alerts in a consistent format, explain scam warnings to customers in plain language, and refuse requests it should not fulfill.

Prompts are also the main doorway attackers use to manipulate AI. The OWASP Top 10 for LLM Applications lists prompt injection as its first risk and also includes system prompt leakage, and the OWASP Top 10 for Agentic Applications released in December 2025 places agent goal hijacking among the highest risks for AI that can act. Criminals use prompts in a different way: the US FBI's 2025 Internet Crime Report identified AI-generated scripts as one of the drivers of nearly $900 million in AI-related losses, and in Japan, record special fraud losses of about 142.3 billion yen in 2025 show how persuasive scripted contact can be.

For defenders, the lesson is twofold. Good prompts make guardian AI more reliable, and every prompt-based system must be designed on the assumption that someone will try to steer it toward harm. Because instructions and data both arrive as text, the boundary between them must be built deliberately rather than assumed.

This paper, prepared while studying for ISC2's new AI security certification, applies CISSP Domains 8 and 1 and AI security Domain 1 (topic 1.2, generative AI and how it is directed) to prompts. It explains what prompts are, how to write them for guardian AI, how they are attacked, and which controls keep them trustworthy.

---
### 1. What a Prompt Is
Instructions, Context, and Questions:

* **System Prompts and User Prompts**: A system prompt is the instruction set by the organization, such as telling a bank assistant never to ask for passwords, while a user prompt is what a person types into the conversation.
* **Context Is Part of the Prompt**: Documents, emails, web pages, and retrieved records added to the prompt also influence the answer, which is why outside content must be handled carefully, as AIG-002-3 explains.
* **The Model Cannot Always Tell Instructions From Data**: Because everything arrives as tokens, introduced in AIG-002-1, a model may follow instructions hidden inside an email or document it was only asked to read, and Info-Tech Research Group warned in December 2026 that AI agents trust even the descriptions of the tools they connect to, giving attackers another place to plant instructions.

### 2. Prompt Engineering for Guardian AI
Clear Instructions Produce Safer Results:

* **Be Specific About Role and Limits**: Prompts that state the task, the audience, the allowed sources, and what the AI must not do produce more consistent and safer answers than short, vague requests.
* **Ask for Evidence and Uncertainty**: Prompts that ask the AI to cite the log lines or documents it used and to say when it is unsure help analysts check results, supporting the validation work noted in AIG-001-5.
* **Test Prompts Like Code**: A small change to a prompt can change behavior across thousands of conversations, so organizations should version, review, and test prompts before release, just as CISSP Domain 8 expects for software changes.

### 3. When Prompts Are Attacked
Prompt Injection and Leakage:

* **Injection Is Real, and Defenses Are Improving**: Direct injection is typed by a user, while indirect injection hides in content the AI reads, such as a web page or email, and a 2026 review found that the best system designs cut indirect injection success from 61.9 percent to as low as 1.6 percent, although every design still left openings, as AIG-004-1 explains.
* **System Prompts Are Not a Secret Vault**: Attackers may trick a model into revealing its system prompt, so passwords, keys, and sensitive business rules should never be placed inside prompts, consistent with the generative AI attacks described in the US NIST AI 100-2e2025.
* **Proposed Prompt Security Rule**: System prompts contain no secrets, outside content, including tool descriptions and tool results, is clearly separated from instructions and treated as untrusted, prompt changes are reviewed and tested before release, and an AI assistant that reads untrusted content may not trigger sensitive actions such as payments, account changes, or data exports without human approval.

### 4. People Who Write and Test Prompts
A Skill That Beginners Can Grow Into:

* **Prompt Reviewers and AI Testers**: Organizations need people who design safe prompts, review changes, and test whether assistants can be manipulated, work that sits between writing, security, and quality assurance.
* **Employers Should Grow This Skill In-House**: Prompt work rewards careful writing and clear thinking more than years of experience, so training beginners for it is a practical way to open entry-level doors and build the future supervisors AI will need.
* **CISSP and AI Security Work Together**: CISSP Domain 8 covers input validation and change control, Domain 1 covers policy and accountability, and AI security Domain 1 introduces prompts as a new kind of input that both guides and endangers generative AI.

### 5. Conclusion
Prompts are how people guide generative AI, and they are also one of the main ways attackers try to misuse it.

The AI assistants of the future should follow their owners' instructions faithfully and refuse instructions hidden in the content they read; they must never let a stranger's text take control of their actions. Understanding system and user prompts, writing specific prompts that ask for evidence, testing prompt changes like code, keeping secrets out of prompts, and requiring human approval before AI acts on untrusted content move guardian AI toward that future.

---
# AIガーディアン AIG-002-2

## 指示（プロンプト）とその設計 — AIにはっきりした指示を与え、その指示を操作から守る

### サマリー・ダイジェスト
プロンプトとは、生成AIのシステムに与えられる指示と情報のまとまりです。よく設計されたプロンプトは、守るAIが、セキュリティの警報を決まった形でまとめ、詐欺の警告をわかりやすい言葉で客に説明し、応じるべきでない依頼を断るのを助けます。

プロンプトは、攻撃者がAIを操作するためのおもな入口でもあります。OWASPのLLMアプリケーションのトップ10は、プロンプト・インジェクションを第1のリスクに挙げ、システム・プロンプトの漏えいもふくめています。2025年12月に公表されたOWASPのエージェント型アプリケーションのトップ10は、エージェントの目的の乗っ取りを、行動できるAIのもっとも高いリスクのひとつに置いています。犯罪者はプロンプトを別の形で使います。アメリカのFBIの2025年のインターネット犯罪報告書は、AIが書いた台本を、AIに関係する約9億ドルの被害の原因のひとつとして挙げ、日本では、2025年の特殊詐欺の被害が約1423億円と過去最悪になったことが、台本どおりの接触がどれほど人を動かしうるかを示しています。

守り手にとっての教訓は二つあります。よいプロンプトは守るAIをより頼れるものにし、そして、プロンプトにもとづくすべてのシステムは、だれかがそれを害のほうへ向けようとすることを前提に設計されなければなりません。指示とデータはどちらも文章として届くため、その境目は、あると思いこむのではなく、意図して作らなければなりません。

本論文は、ISC2の新しいAIセキュリティ認定に向けて勉強しながらまとめたもので、CISSPのドメイン8と1、そしてAIセキュリティのドメイン1（項目1.2、生成AIとその導き方）を、プロンプトに適用します。プロンプトとは何か、守るAIのためにどう書くか、どう攻撃されるか、そしてどの管理策がそれを信頼できるものに保つかを説明します。

---
### 1. プロンプトとは何か
指示、背景、質問:

* **システム・プロンプトとユーザー・プロンプト**: システム・プロンプトは、銀行のアシスタントに決してパスワードを聞かないよう伝えるといった、組織が決める指示です。ユーザー・プロンプトは、人が会話に打ちこむものです。
* **背景もプロンプトの一部**: プロンプトに加えられる文書、メール、ウェブページ、検索された記録も答えに影響します。だから、AIG-002-3で説明するように、外から来た中身は気をつけて扱わなければなりません。
* **モデルはいつも指示とデータを見分けられるわけではない**: AIG-002-1で紹介したように、すべてはトークンとして届くため、モデルは、読むようにたのまれただけのメールや文書の中にかくれた指示に従ってしまうことがあります。2026年12月には、調査会社のインフォテック・リサーチ・グループが、AIエージェントはつながる道具の説明文まで信じてしまうため、攻撃者が指示をしこむ場所がもうひとつ増えると警告しました。

### 2. 守るAIのためのプロンプトの設計
はっきりした指示がより安全な結果を生む:

* **役割と限界をはっきり書く**: 仕事、相手、使ってよい情報源、AIがしてはいけないことを書いたプロンプトは、短くあいまいな依頼よりも、そろっていて安全な答えを生みます。
* **証拠と確かでないところを求める**: 使ったログの行や文書を示し、確かでないときはそう言うようAIに求めるプロンプトは、分析者が結果を確かめるのを助け、AIG-001-5で述べた確認の仕事を支えます。
* **プロンプトをプログラムのように試す**: プロンプトの小さな変更が、何千もの会話のふるまいを変えることがあります。だから組織は、CISSPのドメイン8がソフトウェアの変更に求めるのと同じように、出す前にプロンプトの版を管理し、確かめ、試すべきです。

### 3. プロンプトが攻撃されるとき
プロンプト・インジェクションと漏えい:

* **インジェクションは本当にあるが、守りは強くなっている**: 直接のインジェクションは利用者が打ちこみ、間接のインジェクションは、ウェブページやメールのような、AIが読む中身にかくれています。2026年の研究のまとめでは、もっともよいシステムの設計が、間接のインジェクションの成功率を61.9％から1.6％まで下げました。ただし、AIG-004-1で説明するように、どの設計にもまだすきまが残りました。
* **システム・プロンプトは秘密の金庫ではない**: 攻撃者はモデルをだましてシステム・プロンプトを明かさせることがあるため、パスワード、鍵、大切な業務の決まりは、決してプロンプトの中に置くべきではありません。これはアメリカ国立標準技術研究所のNIST AI 100-2e2025が述べる生成AIへの攻撃と同じ趣旨です。
* **プロンプトのセキュリティの規則（提案）**: システム・プロンプトには秘密を入れず、道具の説明文や道具の結果をふくめて、外から来た中身は指示からはっきり分けて信頼しないものとして扱い、プロンプトの変更は出す前に確かめて試します。信頼できない中身を読むAIのアシスタントは、人の承認なしに、支払い、口座の変更、データの持ち出しといった大切な行動を引き起こしてはなりません。

### 4. プロンプトを書き、試す人々
初心者が育っていける技能:

* **プロンプトの確認者とAIの試験者**: 組織は、安全なプロンプトを設計し、変更を確かめ、アシスタントが操作されうるかを試す人を必要としています。これは、書くこと、セキュリティ、品質の確認のあいだにある仕事です。
* **雇う側はこの技能を自分たちで育てるべき**: プロンプトの仕事は、長年の経験よりも、ていねいに書くことと、はっきり考えることにむくいます。だから、初心者をこの仕事のために育てることは、初級の扉を開き、AIが必要とする未来の監督者を育てる、現実的な方法です。
* **CISSPとAIセキュリティは一緒に働く**: CISSPのドメイン8は入力の確認と変更の管理を、ドメイン1は方針と責任を扱い、AIセキュリティのドメイン1は、生成AIを導きもすれば危険にもさらす新しい種類の入力として、プロンプトを紹介します。

### 5. 結論
プロンプトは人が生成AIを導く方法であり、攻撃者がそれを悪用しようとするおもな方法のひとつでもあります。

未来のAIのアシスタントは、持ち主の指示に忠実に従い、読む中身にかくされた指示は断るものであるべきです。知らない人の文章に、自分の行動を乗っ取らせてはなりません。システム・プロンプトとユーザー・プロンプトを理解し、証拠を求める具体的なプロンプトを書き、プロンプトの変更をプログラムのように試し、秘密をプロンプトに入れず、信頼できない中身にもとづいてAIが行動する前に人の承認を求めることが、守るAIをその未来へ近づけます。
