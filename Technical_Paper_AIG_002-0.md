# AI Guardian AIG-002

## Generative AI and AI Agents — From Systems That Write and Speak to Systems That Act, and Why Defenders Must Keep Them Accountable

### Summary Digest
Generative AI has moved from a novelty to an everyday tool on both sides of the fight against fraud. The US FBI's 2025 Internet Crime Report counted $893,346,472 in losses tied to AI-related complaints, and voice cloning, deepfake images and videos, and AI-generated scripts were among the main drivers. In Japan, the National Police Agency reported that special fraud reached about 142.3 billion yen in 2025, the worst on record, with police impersonation scams that combine phone calls and video calls causing about 100.5 billion yen in losses.

At the same time, organizations are moving from generative AI that writes answers to AI agents that take actions. An industry survey of 750 executives and technical leaders in April 2026 found that 54% of organizations had experienced or suspected an AI agent security or data privacy incident in the past 12 months, while only 19.7% said all of their agents were fully secured and governed before going live. Attackers have noticed: in December 2026, Amazon Web Services reported that attempts to exploit known vulnerabilities in AI software, observed by its MadPot decoy sensors, grew about ninefold between the first and third quarters of 2026.

In December 2025, OWASP released its first Top 10 for Agentic Applications, covering risks such as agent goal hijacking, tool misuse, and identity and privilege abuse.

This paper, prepared while studying for ISC2's new AI security certification, applies CISSP Domains 1 and 8 and AI security Domain 1 (topic 1.2, generative AI and AI agents) to the newest kinds of AI. It explains how generative AI and agents work, how criminals misuse them and defenders use them, and why every agent needs a human owner and clear limits.

---
### 1. What Generative AI Does
Creating New Content From Learned Patterns:

* **Language Models Predict the Next Piece of Text**: A large language model reads text broken into tokens and predicts what comes next, one token at a time, as explained in AIG-002-1.
* **Images, Voice, and Video Can Also Be Generated**: Other generative models create pictures, synthetic speech, and video, which help defenders train staff but also let criminals imitate a relative's voice or fake a video call.
* **Fluent Is Not the Same as Correct**: Generative AI produces convincing language even when facts are wrong or missing, so its output must be checked before anyone relies on it, a limit studied further in AIG-003-1.

### 2. From Chatbots to Agents
AI That Takes Actions, Not Only Answers:

* **An Agent Plans and Uses Tools**: An AI agent receives a goal, breaks it into steps, and calls tools such as search, email, databases, or payment systems to complete the task, as described in AIG-002-5.
* **Prompts, Retrieval, and Fine-Tuning Shape Behavior**: Organizations guide generative AI with instructions, connect it to their own documents through retrieval, and adjust it with extra training, covered in AIG-002-2, AIG-002-3, and AIG-002-4.
* **Criminal Automation Increases Volume**: Fraud groups can use automation to contact many victims and keep conversations going at scale, so defenders watch for machine-speed patterns across calls, messages, and accounts.

### 3. Guardian Generative AI Under Control
Using Generation and Agents Safely:

* **Safeguards Are Improving, Not Finished**: In December 2025, the UK AI Security Institute reported that the time its experts needed to find a general way around the safety rules of newer models had grown from minutes to several hours, yet every model it tested could still be broken, so generative AI and agents still need human owners and firm limits.
* **New Attack Surfaces**: Prompt injection, poisoned retrieval documents, and agents with excessive permissions are risks listed in the OWASP Top 10 for LLM Applications and its agentic list, and the US NIST AI 100-2e2025 classifies attacks on generative AI separately from attacks on predictive AI.
* **Proposed Generative AI and Agent Rule**: Every generative AI system and agent must have a named human owner, a written list of the tools and data it may use, and logs of its actions, and any action that moves money, changes accounts, deletes data, or contacts customers outside approved templates requires approval from a trained person.

### 4. People Who Keep Agents Accountable
Human Owners for Machine Workers:

* **New Roles Around Generative AI**: Organizations in both Japan and the United States need people who review AI output, manage agent permissions, test for prompt injection, and investigate AI-related fraud.
* **Agents Do Not Remove the Need to Train Beginners**: If employers let agents handle entry-level tasks and stop hiring newcomers, they lose the pipeline of people who will one day supervise those agents, so pairing beginners with AI tools under mentorship is an investment in future oversight.
* **CISSP and AI Security Work Together**: CISSP Domain 1 covers governance and accountability, Domain 8 covers secure software development, and AI security Domain 1 adds the generative AI and agent concepts that let defenders apply both to modern systems.

### 5. Conclusion
Generative AI and AI agents have expanded what machines can do, from writing and speaking to taking actions in real systems, and criminals and defenders are both using these new capabilities.

The generative AI and agents of the future should explain what they did and why, act only within the permissions people give them, and stop for human approval before high-impact steps; they must never become systems that act on their own with no one accountable. Understanding how generative models and agents work, which new risks they create, and why every agent needs a human owner, limited permissions, and logs prepares defenders to build that future.

---
# AIガーディアン AIG-002

## 生成AIとAIエージェント — 書いて話すシステムから行動するシステムへ、そして守り手がそれに責任を持たせ続けなければならない理由

### サマリー・ダイジェスト
生成AIは、詐欺との戦いの両側で、めずらしいものから毎日の道具へと変わりました。アメリカのFBIの2025年のインターネット犯罪報告書は、AIに関係する苦情に結びついた被害を8億9334万6472ドルと数え、声のなりすまし、ディープフェイクの画像と動画、AIが書いた台本が、そのおもな原因に含まれていました。日本では、警察庁が、2025年の特殊詐欺の被害が約1423億円に達し過去最悪となり、電話とビデオ通話を組み合わせるニセ警察詐欺が約1005億円の被害を出したと報告しました。

同時に、組織は、答えを書く生成AIから、行動するAIエージェントへと移りつつあります。2026年4月に750人の経営者と技術のリーダーに行われた業界の調査は、組織の54%が、過去12か月にAIエージェントのセキュリティまたはデータのプライバシーの事案を経験したか、その疑いがあったと答える一方で、すべてのエージェントが本番の前に完全に守られ管理されていると答えたのは19.7%だけだったことを示しました。攻撃者もそこに目をつけています。2026年12月、アマゾン・ウェブ・サービス（AWS）は、おとりのセンサー網「MadPot」が観測した、AIのソフトウェアの知られた弱点をねらう試みが、2026年の1〜3月から7〜9月までに約9倍に増えたと報告しました。

2025年12月には、OWASPが、初めてのエージェント型アプリケーションのトップ10を公表し、エージェントの目的の乗っ取り、道具の悪用、身元と権限の悪用といったリスクを取り上げました。

本論文は、ISC2の新しいAIセキュリティ認定に向けて勉強しながらまとめたもので、CISSPのドメイン1と8、そしてAIセキュリティのドメイン1（項目1.2、生成AIとAIエージェント）を、もっとも新しい種類のAIに適用します。生成AIとエージェントがどう動くか、犯罪者がそれをどう悪用し、守り手がどう使うかを説明し、すべてのエージェントに人の持ち主とはっきりした限界が要る理由を示します。

---
### 1. 生成AIがすること
学んだ型から新しい中身を作る:

* **言語モデルは次の文章のかけらを予測する**: AIG-002-1で説明するように、大規模言語モデルは、トークンに分けられた文章を読み、次に来るものを1トークンずつ予測します。
* **画像、声、動画も作られる**: ほかの生成モデルは、絵、合成の声、動画を作ります。これは、守り手が職員を訓練するのを助けますが、犯罪者が家族の声をまねたり、ビデオ通話を偽ったりすることも可能にします。
* **なめらかであることは正しいことと同じではない**: 生成AIは、事実がまちがっていたり足りなかったりしても、もっともらしい言葉を作るため、だれかが頼る前に、その出力は確かめられなければなりません。この限界はAIG-003-1でさらに学びます。

### 2. チャットボットからエージェントへ
答えるだけでなく、行動するAI:

* **エージェントは計画し、道具を使う**: AIG-002-5で述べるように、AIエージェントは目的を受け取り、それを手順に分け、検索、メール、データベース、支払いのシステムといった道具を呼び出して、仕事をやりとげます。
* **指示、検索、追加の学習がふるまいを形づくる**: 組織は、指示で生成AIを導き、検索で自分たちの文書につなぎ、追加の学習で調整します。これらはAIG-002-2、AIG-002-3、AIG-002-4で扱います。
* **犯罪者の自動化は量を増やす**: 詐欺のグループは、自動化を使って多くの被害者に連絡し、大きな規模で会話を続けることができます。だから守り手は、電話、メッセージ、口座にまたがる機械の速さの型に目を配ります。

### 3. 管理の下にある守る生成AI
生成とエージェントを安全に使う:

* **守りは強くなっているが、まだ完成していない**: 2025年12月、イギリスのAIセキュリティ研究所は、新しいモデルの安全の決まりを広くすりぬける方法を専門家が見つけるのにかかる時間が、数分から数時間にのびたと報告しました。それでも、試したどのモデルもまだ破ることができました。だから、生成AIとエージェントには、今も人の持ち主としっかりした限度が必要です。
* **新しい攻撃の入口**: プロンプト・インジェクション、汚された検索用の文書、権限の多すぎるエージェントは、OWASPのLLMアプリケーションのトップ10とそのエージェント型のリストにあるリスクです。アメリカ国立標準技術研究所のNIST AI 100-2e2025は、生成AIへの攻撃を、予測AIへの攻撃とは分けて分類しています。
* **生成AIとエージェントの規則（提案）**: すべての生成AIのシステムとエージェントには、名前のある人の持ち主、使ってよい道具とデータを書いた一覧、行動の記録がなければなりません。お金を動かす、口座を変える、データを消す、認められたひな形の外で客に連絡する行動には、訓練を受けた人の承認が要ります。

### 4. エージェントに責任を持たせる人々
機械の働き手のための人の持ち主:

* **生成AIをめぐる新しい役割**: 日本とアメリカの組織は、AIの出力を確かめ、エージェントの権限を管理し、プロンプト・インジェクションを試し、AIに関係する詐欺を調べる人を必要としています。
* **エージェントがいても初心者を育てる必要はなくならない**: 雇う側が初級の仕事をエージェントにまかせ、新しく来る人を採るのをやめれば、いつかそのエージェントを監督する人の流れを失います。だから、指導の下で初心者とAIの道具を組ませることは、未来の監督への投資です。
* **CISSPとAIセキュリティは一緒に働く**: CISSPのドメイン1は統治と責任を、ドメイン8は安全なソフトウェアの開発を扱い、AIセキュリティのドメイン1は、守り手が両方を今のシステムにあてはめられるようにする、生成AIとエージェントの考え方を加えます。

### 5. 結論
生成AIとAIエージェントは、書いたり話したりすることから、本物のシステムで行動することへと、機械ができることを広げ、犯罪者も守り手もこの新しい力を使っています。

未来の生成AIとエージェントは、何をなぜしたのかを説明でき、人が与えた権限の中でだけ行動し、影響の大きい手順の前には人の承認を待つものであるべきです。だれも責任を持たないまま、自分だけで行動するシステムになってはなりません。生成モデルとエージェントがどう働くか、どんな新しいリスクを生むか、そしてなぜすべてのエージェントに人の持ち主、限られた権限、記録が要るのかを理解することが、その未来を作る準備になります。
