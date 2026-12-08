# AI Guardian AIG-002-5

## AI Agents That Use Tools — Giving AI the Power to Act While Keeping Permissions, Logs, and People in Control

### Summary Digest
An AI agent is a generative AI system that can do more than answer. It receives a goal, plans steps, and uses tools such as email, calendars, ticket systems, databases, code, and payment services to carry out the work.

Agents are spreading quickly. An industry survey of 750 executives and technical leaders in April 2026 found that 54% of organizations had experienced or suspected an AI agent security or data privacy incident in the past 12 months, while only 19.7% said all of their agents were fully secured and governed before going live. A 2026 identity security survey found that only 34% of organizations apply the same security controls to AI agents as to their human workforce. In December 2025, the OWASP GenAI Security Project released its first Top 10 for Agentic Applications, highlighting risks such as agent goal hijacking, tool misuse, and identity and privilege abuse.

Criminals are also automating their work: a 2026 call security industry report found that 31% of consumers said they had received a deepfake voice call, and automation lets fraud groups reach far more people than human callers alone. In December 2026, Amazon Web Services reported that an attack it judged, with moderate confidence, to be run by an autonomous AI agent carried out 94 operations against one of its decoy servers in 12.7 minutes and located a credential-stealing function within 348 milliseconds of reading the server's tool descriptions. Defenders therefore need to understand agents from both sides, as helpers in security operations and as targets and tools of attackers.

This paper, prepared while studying for ISC2's new AI security certification, applies CISSP Domains 5 and 7 and AI security Domain 1 (topic 1.2, AI agents and agentic systems) to AI that takes actions. It explains how agents work, how they are used and misused, and which controls keep people in charge.

---
### 1. How an Agent Works
Goal, Plan, Tools, and Memory:

* **The Model Plans the Steps**: Given a goal such as "investigate this alert," a language model, introduced in AIG-002-1, decides which steps to take and in what order.
* **Tools Turn Words Into Actions**: The agent calls tools through software connections called APIs to search logs, read tickets, send messages, or change settings, and standard connection protocols such as the Model Context Protocol (MCP) now make it easy to link many tools to one agent.
* **Memory and Loops Extend Its Reach**: Agents may store notes between steps and repeat actions until a goal is met, which makes them powerful but also lets a single mistake repeat many times.

### 2. Guardian Agents and Criminal Agents
The Same Design, Opposite Purposes:

* **Guardian Agents in Security Operations**: Agents can gather evidence for an alert, check whether a login matches known patterns, and prepare a case summary for an analyst, leaving the decision to a person, consistent with AIG-001-5.
* **Criminal Automation at Scale**: Fraud groups can use automated systems to contact many people and keep conversations going, so defenders look for machine-speed activity and coordinated patterns across many accounts.
* **Agents as Targets**: An agent that reads emails or web pages can be steered by hidden instructions, as explained in AIG-002-2, and an agent with broad access becomes a valuable target for anyone who can redirect it; in 2026, MCP servers left reachable without authentication were found being exploited in real attacks.

### 3. Controls for Agents
Least Privilege for Machines:

* **Governments Are Setting Shared Expectations**: In April 2026, six national cybersecurity agencies from the United States, Australia, Canada, New Zealand, and the United Kingdom released joint guidance asking organizations to give each agent its own identity and only the privileges it needs, a topic expanded in AIG-008-4, and in December 2026 Microsoft urged the US Congress to require that AI agents carry their own IDs and explicit permissions with safeguards that can stop harmful actions, although many organizations have not yet applied these ideas.
* **Limit Tools and Require Approval for Impact**: Agents receive only the tools and data their task requires, and high-impact actions pause for human approval, consistent with the tool misuse risks described by OWASP and the attack categories in the US NIST AI 100-2e2025.
* **Proposed AI Agent Control Rule**: Every agent has a named human owner, its own identity, a written list of allowed tools, spending and action limits, complete logs, and an emergency stop; actions that move money, change access, delete data, or contact people outside approved channels require human approval; and high-risk agents run in isolated environments.

### 4. People Who Supervise Agents
Managers for a Digital Workforce:

* **Agent Owners and Identity Administrators**: People who assign agent permissions, review logs, and respond when an agent behaves unexpectedly are becoming core security roles, and their work depends on giving every agent its own identity, because agents that share credentials with other agents or with humans make it impossible to tell which one caused a problem.
* **Supervising Agents Requires a Pipeline of People**: Employers tempted to replace entry-level staff with agents should remember that someone must learn the work well enough to supervise those agents, and hiring and training beginners alongside agents keeps that knowledge in human hands.
* **CISSP and AI Security Work Together**: CISSP Domain 5 covers identity and least privilege, Domain 7 covers monitoring and incident response, and AI security Domain 1 introduces the agent concepts that later domains build upon.

### 5. Conclusion
AI agents turn generative AI from a system that answers into a system that acts, which multiplies both their value to defenders and the damage they can cause if misused or hijacked.

The AI agents of the future should carry their own identity, act only within limits people set, and pause for human approval before high-impact steps; they must never become powerful accounts that no one watches or can stop. Giving each agent its own identity and only the privileges it needs, logging every action, requiring human approval for high-impact steps, and keeping an emergency stop ready let organizations benefit from agents while people stay in charge.

---
# AIガーディアン AIG-002-5

## 道具を使うAIエージェント — 権限、記録、人による管理を保ちながら、AIに行動する力を与える

### サマリー・ダイジェスト
AIエージェントとは、答える以上のことができる生成AIのシステムです。目的を受け取り、手順を計画し、メール、予定表、受付の管理のシステム、データベース、プログラム、支払いのサービスといった道具を使って仕事をやりとげます。

エージェントは急速に広がっています。2026年4月に750人の経営者と技術のリーダーに行われた業界の調査は、組織の54%が、過去12か月にAIエージェントのセキュリティまたはデータのプライバシーの事案を経験したか、その疑いがあったと答える一方で、すべてのエージェントが本番の前に完全に守られ管理されていると答えたのは19.7%だけだったことを示しました。2026年の身元のセキュリティの調査は、AIエージェントに、人の働き手と同じセキュリティの管理策をあてはめている組織は34%しかないことを示しました。2025年12月には、OWASPの生成AIセキュリティ・プロジェクトが、初めてのエージェント型アプリケーションのトップ10を公表し、エージェントの目的の乗っ取り、道具の悪用、身元と権限の悪用といったリスクを取り上げました。

犯罪者も自分たちの仕事を自動化しています。2026年の通話のセキュリティ業界の報告書は、消費者の31%が、ディープフェイクの声の電話を受けたことがあると答えたことを示し、自動化によって、詐欺のグループは人がかける電話だけよりはるかに多くの人に届くようになります。2026年12月、アマゾン・ウェブ・サービス（AWS）は、自律型のAIエージェントが行ったと中程度の確からしさで判断した攻撃が、おとりのサーバーのひとつに対して12.7分間に94回の操作を行い、サーバーの道具の説明文を読んでから348ミリ秒以内に、認証情報を盗むための機能を見つけたと報告しました。だから守り手は、セキュリティの運用の助け手として、そして攻撃者の標的と道具として、エージェントを両側から理解する必要があります。

本論文は、ISC2の新しいAIセキュリティ認定に向けて勉強しながらまとめたもので、CISSPのドメイン5と7、そしてAIセキュリティのドメイン1（項目1.2、AIエージェントとエージェント型のシステム）を、行動するAIに適用します。エージェントがどう働くか、どう使われ悪用されるか、そしてどの管理策が人を責任者に保つかを説明します。

---
### 1. エージェントはどう働くか
目的、計画、道具、記憶:

* **モデルが手順を計画する**: 「この警報を調べて」といった目的を与えられると、AIG-002-1で紹介した言語モデルが、どの手順をどの順番で行うかを決めます。
* **道具がことばを行動に変える**: エージェントは、APIと呼ばれるソフトウェアのつなぎ口を通して道具を呼び出し、ログを検索し、受付の記録を読み、メッセージを送り、設定を変えます。今ではモデル・コンテキスト・プロトコル（MCP）のような標準のつなぎ方の決まりによって、ひとつのエージェントに多くの道具をつなぐのがかんたんになっています。
* **記憶とくり返しが届く範囲を広げる**: エージェントは手順のあいだにメモを残し、目的がかなうまで行動をくり返すことがあります。これはエージェントを力強いものにしますが、ひとつのまちがいが何度もくり返されることにもなります。

### 2. 守るエージェントと犯罪のエージェント
同じ設計、反対の目的:

* **セキュリティの運用での守るエージェント**: AIG-001-5と同じように、エージェントは、警報の証拠を集め、ログインが知られた型に合うかを確かめ、分析者のために事例のまとめを用意し、決定は人にまかせることができます。
* **大きな規模での犯罪者の自動化**: 詐欺のグループは、自動のシステムを使って多くの人に連絡し、会話を続けることができます。だから守り手は、機械の速さの動きと、多くの口座にまたがる息の合った型を探します。
* **標的としてのエージェント**: AIG-002-2で説明したように、メールやウェブページを読むエージェントは、かくれた指示によって進む方向を変えられることがあり、広いアクセスを持つエージェントは、それを別の方向へ向けられるだれにとっても価値の高い標的になります。2026年には、認証なしでだれでもつなげる状態のMCPサーバーが、実際の攻撃で悪用されていたことも確認されました。

### 3. エージェントのための管理策
機械のための最小の権限:

* **政府が共通の期待を示し始めている**: 2026年4月、アメリカ、オーストラリア、カナダ、ニュージーランド、イギリスの6つのサイバーセキュリティ機関が、それぞれのエージェントに自分の身元と必要な権限だけを与えるよう組織に求める、共同の手引きを公表しました。この話題はAIG-008-4で広げます。2026年12月には、マイクロソフトもアメリカの議会に対し、AIエージェントに個別のIDとはっきりした権限を持たせ、害のある動きを止められる安全装置を備えるよう求めました。ただし、多くの組織はまだこれらの考え方をあてはめていません。
* **道具を限り、影響の大きい行動には承認を求める**: エージェントには、仕事に必要な道具とデータだけを与え、影響の大きい行動は、人の承認を待つために止まります。これは、OWASPが述べる道具の悪用のリスクと、アメリカ国立標準技術研究所のNIST AI 100-2e2025の攻撃の分類と同じ趣旨です。
* **AIエージェントの管理の規則（提案）**: すべてのエージェントには、名前のある人の持ち主、自分の身元、使ってよい道具を書いた一覧、お金と行動の上限、完全な記録、緊急停止があります。お金を動かす、アクセスを変える、データを消す、認められた手段の外で人に連絡する行動には人の承認が要り、リスクの高いエージェントは切りはなされた環境で動きます。

### 4. エージェントを監督する人々
デジタルの働き手のための管理者:

* **エージェントの持ち主と身元の管理者**: エージェントの権限を決め、記録を確かめ、エージェントが思いがけないふるまいをしたときに対応する人は、セキュリティの中心の役割になりつつあります。その仕事は、すべてのエージェントにそれぞれの身元を与えることが前提です。ほかのエージェントや人と認証情報を共有するエージェントでは、問題を起こしたのがどれなのかを見分けられないからです。
* **エージェントの監督には人の流れが要る**: 初級の職員をエージェントに置きかえたくなる雇い主は、だれかがその仕事を、エージェントを監督できるほどよく学ばなければならないことを思い出すべきです。エージェントとならんで初心者を採り育てることが、その知識を人の手に保ちます。
* **CISSPとAIセキュリティは一緒に働く**: CISSPのドメイン5は身元と最小の権限を、ドメイン7は監視と事案への対応を扱い、AIセキュリティのドメイン1は、のちのドメインが土台にするエージェントの考え方を紹介します。

### 5. 結論
AIエージェントは、生成AIを、答えるシステムから行動するシステムへと変えます。それは、守り手にとっての価値と、悪用されたり乗っ取られたりしたときに起こしうる害の両方を、何倍にもします。

未来のAIエージェントは、自分の身元を持ち、人が決めた限度の中でだけ行動し、影響の大きい手順の前には人の承認を待つものであるべきです。だれも見ておらず、だれも止められない、強い力を持つアカウントになってはなりません。エージェントにそれぞれの身元と必要な権限だけを与え、すべての行動を記録し、影響の大きい手順には人の承認を求め、緊急停止をいつでも使えるようにしておくことで、組織は、人が責任者であり続けながら、エージェントの恩恵を受けられます。
