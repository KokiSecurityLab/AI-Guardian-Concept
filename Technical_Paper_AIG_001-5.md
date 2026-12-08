# AI Guardian AIG-001-5

## AI on the Side of Defenders — How Guardian AI Helps Stop Fraud and Cyberattacks While People Stay in Charge

### Summary Digest
AI is not only a weapon for criminals; it is becoming one of the most important tools defenders have. Payment industry research published in 2026 found that 85% of organizations report returns from using AI for fraud case triage, investigation, and transaction pattern recognition, 83% say AI has reduced false positives, and 90% of payment leaders expect higher losses in the next three years if they do not increase their use of AI in fraud prevention.

The need is urgent. In the United States, the FBI received over one million internet crime complaints in 2025, about 3,000 per day, and investment fraud alone caused $8.648 billion in reported losses. In Japan, special fraud and social media investment and romance fraud together reached record levels in 2025, with fraud combining phone calls, messaging apps, video calls, and fake websites becoming common.

No human team can review this volume alone, but AI also brings new demands: ISC2 research in July 2026 found that 63% of security professionals spend more time reviewing and validating AI outputs.

This paper, prepared while studying for ISC2's new AI security certification, applies CISSP Domains 7 and 1 and AI security Domain 1 (topic 1.7, AI solutions and use cases, including AI in security operations) to guardian AI. It describes how AI helps defenders, where it falls short, and why people must stay in charge.

---
### 1. How Guardian AI Helps
Speed and Scale Against Fraud and Attacks:

* **Real-Time Payment and Account Protection**: AI scores transactions and logins in milliseconds, holding suspicious payments for review before money leaves an account, consistent with AIG-001-2.
* **Scam Call, Message, and Link Filtering**: Telecommunications providers and devices use AI to warn people about likely scam calls, texts, and websites, including on-device analysis described in AIG-001-4.
* **Security Operations Support**: AI helps security teams sort alerts, summarize incidents, and find connections across large volumes of logs, introduced further in AIG-009.

### 2. Where Guardian AI Falls Short
Limits Defenders Must Understand:

* **False Positives and Missed Fraud**: AI may block legitimate customers or miss new scams it has not learned, so its results must be measured and tuned, as discussed in AIG-003-2.
* **Criminals Adapt Quickly**: Fraud groups test defenses and change tactics, such as combining several communication channels, so models must be updated with new data under human oversight.
* **AI Creates New Work**: Validating AI findings and investigating flagged cases require skilled people, and organizations that ignore this burden risk exhausted teams and missed threats.

### 3. Keeping People in Charge
Guardian AI Works for People:

* **AI Recommends, People Decide**: AI should present evidence and confidence levels so analysts can understand why something was flagged and make informed decisions.
* **Guardian AI Can Be Attacked Too, and Defenses Are Improving**: Criminals may try to poison fraud models, evade detection, or manipulate AI assistants used by defenders, consistent with the US NIST AI 100-2e2025, but a 2026 review found that the best system designs cut successful hidden-instruction attacks on AI assistants from 61.9 percent to as low as 1.6 percent, although every design still left openings.
* **Proposed Guardian AI Operations Rule**: AI may automatically hold suspicious transactions, warn users, and prioritize alerts, but closing accounts, reporting people to law enforcement, and releasing or permanently blocking funds are decided by trained human analysts, and the time saved by AI is reinvested in investigation and customer protection rather than in cutting qualified staff.

### 4. People Who Work With Guardian AI
Defenders and AI as a Team:

* **Fraud Analysts and SOC Analysts Lead the Response**: Analysts who understand both fraud patterns and AI tools turn AI alerts into protection for real victims.
* **Today's Beginners Are Tomorrow's Guardians**: ISC2 research in July 2026 found that 56% of professionals say AI has reduced the need for entry-level roles while 53% say AI is creating new ones, so employers who hire and train beginners for these new roles protect families today and secure the human oversight AI will need in the future.
* **CISSP and AI Security Work Together**: CISSP Domain 7 covers security operations and investigations, Domain 1 covers ethics and risk, and AI security Domain 1 covers the AI use cases, including AI in security operations, that defenders now rely on.

### 5. Conclusion
Guardian AI gives defenders the speed and scale needed to fight record levels of fraud and cyberattacks, but it works best as a teammate under human leadership.

The guardian AI of the future should stop fraud faster than criminals can adapt while always showing its evidence and leaving decisions about people to trained analysts, and it must never become a reason to cut the people who protect customers. Using AI for real-time protection, understanding its limits, letting AI recommend while people decide, protecting guardian AI from attack, and growing skilled analysts make AI a true guardian for the people it serves.

---
# AIガーディアン AIG-001-5

## 守る側のAI — 人が責任者であり続けながら、守るAIが詐欺とサイバー攻撃を止めるのを助けるしくみ

### サマリー・ダイジェスト
AIは犯罪者のための武器であるだけでなく、守り手が持つもっとも大切な道具のひとつになりつつあります。2026年に公表された決済業界の研究は、組織の85%が、詐欺の事例の仕分け、調査、取引の型の見分けにAIを使うことで成果を得ていると報告し、83%がAIによって誤った警報が減ったと言い、決済のリーダーの90%が、詐欺の防止でAIの使用を増やさなければ、これからの3年でより大きな損失が出ると予想していることを示しました。

必要は差し迫っています。アメリカでは、FBIが2025年に100万件を超える、1日に約3,000件のインターネット犯罪の苦情を受け、投資詐欺だけで86億4800万ドルの報告された被害が出ました。日本では、特殊詐欺とSNS型投資・ロマンス詐欺が合わせて2025年に過去最悪の水準に達し、電話、メッセージのアプリ、ビデオ通話、偽のサイトを組み合わせる詐欺がよく見られるようになりました。

どんな人のチームもこの量をひとりで確かめることはできませんが、AIは新しい求めももたらします。2026年7月のISC2の研究は、セキュリティの専門家の63%が、AIの出力の確認と検証により多くの時間を使っていることを示しました。

本論文は、ISC2の新しいAIセキュリティ認定に向けて勉強しながらまとめたもので、CISSPのドメイン7と1、そしてAIセキュリティのドメイン1（項目1.7、セキュリティの運用でのAIを含む、AIの仕組みと使い道）を、守るAIに適用します。AIが守り手をどう助けるか、どこで足りないかを説明し、人が責任者であり続けなければならない理由を示します。

---
### 1. 守るAIがどう助けるか
詐欺と攻撃に対する速さと規模:

* **その場での支払いと口座の保護**: AIG-001-2と同じように、AIは取引とログインに1000分の1秒単位で点数をつけ、お金が口座を出る前に、疑わしい支払いを確認のために止めます。
* **詐欺の電話、メッセージ、リンクのふるい分け**: AIG-001-4で述べた機器の上での分析を含め、通信の会社と機器はAIを使って、詐欺らしい電話、メッセージ、ウェブサイトについて人に警告します。
* **セキュリティの運用の支え**: AIG-009でさらに紹介するように、AIは、セキュリティのチームが警報を仕分け、事案をまとめ、大量のログにわたるつながりを見つけるのを助けます。

### 2. 守るAIが足りないところ
守り手が理解しなければならない限界:

* **誤った警報と見逃した詐欺**: AIは正しい客を止めたり、学んでいない新しい詐欺を見逃したりすることがあるため、AIG-003-2で述べるように、その結果は測られ、調整されなければなりません。
* **犯罪者はすばやく合わせてくる**: 詐欺のグループは守りを試し、いくつもの連絡の手段を組み合わせるといった手口に変えるため、モデルは人の監督の下で新しいデータとともに更新されなければなりません。
* **AIは新しい仕事を生む**: AIの発見を確かめ、知らされた事例を調べるには熟練した人が要り、この重荷を無視する組織は、疲れ果てたチームと見逃した脅威のリスクを負います。

### 3. 人を責任者に保つ
守るAIは人のために働く:

* **AIが勧め、人が決める**: AIは、分析者が、なぜ何かが知らされたかを理解し、よく考えた決定を下せるよう、証拠と確かさの度合いを示すべきです。
* **守るAIも攻撃されることがあるが、守りは強くなっている**: 犯罪者は、詐欺のモデルを汚したり、検知を逃れたり、守り手が使うAIのアシスタントを操作したりしようとするかもしれません。これはアメリカ国立標準技術研究所のNIST AI 100-2e2025と同じ趣旨です。それでも、2026年の研究のまとめでは、もっともよいシステムの設計が、AIのアシスタントへのかくれた指示による攻撃の成功率を、61.9％から1.6％まで下げました。ただし、どの設計にもまだすきまが残りました。
* **守るAIの運用の規則（提案）**: AIは、疑わしい取引を自動で止め、利用者に警告し、警報に優先順位をつけてかまいません。しかし、口座を閉じること、人を警察に届けること、お金を解き放つか永久に止めるかは、訓練を受けた人の分析者が決め、AIが節約した時間は、有資格の人を減らすことではなく、調査と客の保護に投資し直されます。

### 4. 守るAIと一緒に働く人々
チームとしての守り手とAI:

* **詐欺の分析者とSOCの分析者が対応を率いる**: 詐欺の型とAIの道具の両方を理解する分析者が、AIの警報を本当の被害者の保護に変えます。
* **今日の初心者が明日の守り手**: 2026年7月のISC2の研究は、専門家の56%がAIによって初級の役割の必要が減ったと言う一方で、53%がAIが新しい初級の役割を生んでいると言っていることを示しており、この新しい役割に初心者を採って育てる雇い主は、今日家族を守り、AIが未来に必要とする人の監督を確かなものにします。
* **CISSPとAIセキュリティは一緒に働く**: CISSPのドメイン7はセキュリティの運用と調査を、ドメイン1は倫理とリスクを扱い、AIセキュリティのドメイン1は、セキュリティの運用でのAIを含む、守り手が今頼るAIの使い道を扱います。

### 5. 結論
守るAIは、過去最悪の水準の詐欺とサイバー攻撃と戦うのに要る速さと規模を守り手に与えますが、人のリーダーシップの下での仲間として、いちばんよく働きます。

未来の守るAIは、犯罪者が手口を変えるより速く詐欺を止めながら、いつも証拠を示し、人についての決定は訓練を受けた分析者にまかせるものであるべきです。客を守る人を減らす理由になってはなりません。その場での保護にAIを使い、その限界を理解し、AIに勧めさせながら人が決め、守るAIを攻撃から守り、熟練した分析者を育てることで、AIは、それが仕える人々にとって本当の守り手になります。
