# AI Guardian AIG-001

## AI Basics for Security Defenders — Why Every Defender Must Understand the Technology That Both Protects and Deceives

### Summary Digest
Artificial intelligence now sits on both sides of the fight against fraud and cyberattacks. The US FBI's 2025 Internet Crime Report recorded 1,008,597 complaints and $20.877 billion in reported losses, a 26% increase from 2024, and for the first time included a section on artificial intelligence, counting 22,364 AI-related complaints with about $893 million in losses.

In Japan, the National Police Agency reported 27,832 cases of special fraud in 2025 with losses of about 142.3 billion yen, roughly double the previous year and the worst on record, while police impersonation scams alone accounted for about 100.5 billion yen.

At the same time, payment industry research in 2026 found that 85% of organizations report returns from using AI for fraud triage, investigation, and transaction pattern recognition, and 83% say AI has reduced false positives. The same technology that criminals use to clone voices and write convincing messages is helping banks and security teams stop fraud in real time.

This paper, prepared while studying for ISC2's new AI security certification, applies CISSP Domains 1 and 7 and AI security Domain 1 (AI Concepts and Security Fundamentals) to the basics every defender needs. It explains what AI is in plain terms, how it is used for and against people, and why trained humans must stay in charge.

---
### 1. What AI Is, in Plain Terms
Systems That Learn Patterns From Data:

* **AI Finds Patterns Instead of Following Fixed Rules**: Traditional security tools follow rules written by people, while AI systems learn patterns from examples, such as thousands of past fraudulent and legitimate transactions, as explained in AIG-001-2.
* **A Model Is the Learned Result**: Training produces a model, a file of numbers called weights that captures what the system learned, which makes models valuable assets that must be protected like any other sensitive data, as described in AIG-001-3.
* **Generative AI Creates New Content**: Some AI systems create text, images, audio, and video, which is useful for defenders but also lets criminals produce fake voices and messages at scale, as introduced in AIG-002.

### 2. The Same Tool on Two Sides
Guardian AI and Criminal AI:

* **AI That Protects People**: Banks use AI to flag unusual payments within seconds, phone carriers filter scam calls and messages, and security teams use AI to sort alerts faster, as explored in AIG-001-5.
* **AI That Helps Criminals**: The FBI reports that criminals use AI to create fake social profiles, voice clones, identification documents, and videos of public figures or loved ones to deceive victims.
* **What Connects Them**: Both sides use the same underlying technology, so defenders must understand how AI works to predict how it can be misused and to protect the AI systems they deploy.

### 3. Learning AI as a Security Professional
Building on What Defenders Already Know:

* **CISSP Knowledge Transfers to AI**: Concepts such as least privilege, defense in depth, and input validation all apply to AI, for example input validation becomes defense against prompt injection, as introduced in AIG-004-1.
* **AI Can Be Wrong or Attacked, but Safeguards Are Improving**: AI systems can make confident mistakes and can be attacked through poisoned data, manipulated inputs, or stolen models, as classified in the US NIST AI 100-2e2025, although the UK AI Security Institute reported in December 2025 that finding a general way around the safety rules of newer models took its experts hours rather than minutes, while every model could still be broken.
* **Proposed Guardian AI Rule**: AI may help detect fraud and attacks at a speed no team could match alone, but decisions that affect people's money, accounts, freedom, or safety are confirmed by trained human professionals, organizations do not reduce qualified security staff simply because they adopt AI, and they invest in training newcomers who will become tomorrow's defenders.

### 4. People Who Guard Against AI Misuse
A Growing Need for Skilled Defenders:

* **New Roles for a New Threat**: Fraud analysts, AI security engineers, and security operations staff who understand AI are needed in both Japan and the United States as AI-enabled fraud grows.
* **Employers Must Open the Door to Beginners**: If employers hire only experienced people and refuse to pay for training newcomers, fewer young people will study AI security, and in the future there may not be enough skilled humans to oversee increasingly capable AI, so investing in beginners today is how humanity keeps AI under human direction tomorrow.
* **CISSP and AI Security Work Together**: CISSP Domain 1 covers risk and governance, Domain 7 covers security operations and fraud investigation, and AI security Domain 1 adds the AI fundamentals that let defenders apply that knowledge to modern systems.

### 5. Conclusion
AI is now a tool for both protection and deception, and every security defender needs a solid understanding of how it works.

The AI of the future should help people protect money, accounts, and safety while leaving the final decision to trained humans, and it must never become a reason to stop training the people who supervise it. Understanding that AI learns patterns from data, recognizing models as valuable assets, seeing how the same technology serves both guardians and criminals, building on existing security knowledge, and growing a skilled workforce prepare defenders for that future.

---
# AIガーディアン AIG-001

## セキュリティの守り手のためのAIの基本 — 守ることにも、だますことにも使われる技術を、すべての守り手が理解しなければならない理由

### サマリー・ダイジェスト
人工知能は今、詐欺とサイバー攻撃との戦いの両側にいます。アメリカのFBIの2025年インターネット犯罪報告書は、1,008,597件の苦情と208億7700万ドルの報告された被害を記録し、2024年から26%増えました。そして初めて人工知能についての章を設け、22,364件のAIに関わる苦情と約8億9300万ドルの被害を数えました。

日本では、警察庁が、2025年の特殊詐欺は27,832件、被害額は約1423億円で、前年のほぼ2倍、過去最悪だったと報告し、警察官をかたる「ニセ警察詐欺」だけで約1005億円にのぼりました。

同時に、2026年の決済業界の研究は、組織の85%が、詐欺の仕分け、調査、取引の型の見分けにAIを使うことで成果を得ていると報告し、83%がAIによって誤った警報が減ったと言っていることを示しました。犯罪者が声をまね、もっともらしいメッセージを書くのに使うのと同じ技術が、銀行とセキュリティのチームが詐欺をその場で止めるのを助けています。

本論文は、ISC2の新しいAIセキュリティ認定に向けて勉強しながらまとめたもので、CISSPのドメイン1と7、そしてAIセキュリティのドメイン1（AIの基本とセキュリティの基礎）を、すべての守り手に必要な基本に適用します。AIとは何かをわかりやすく説明し、それが人のためにも人に対しても使われる様子を示し、訓練を受けた人が責任者であり続けなければならない理由を示します。

---
### 1. わかりやすく言うとAIとは何か
データから型を学ぶシステム:

* **AIは決まったルールに従う代わりに型を見つける**: AIG-001-2で説明するように、従来のセキュリティの道具は人が書いたルールに従いますが、AIのシステムは、何千もの過去の詐欺の取引と正しい取引のような例から型を学びます。
* **モデルとは学んだ結果のこと**: AIG-001-3で述べるように、学習はモデル、つまりシステムが学んだことを収めた「重み」と呼ばれる数字のファイルを生み出し、そのためモデルは、ほかの機密のデータと同じように守らなければならない価値のある資産になります。
* **生成AIは新しい中身を作る**: AIG-002で紹介するように、文章、画像、音声、動画を作るAIのシステムもあり、守り手に役立つ一方で、犯罪者が偽の声やメッセージを大量に作ることも可能にしています。

### 2. 両側にある同じ道具
守るAIと、犯罪のAI:

* **人を守るAI**: AIG-001-5で探るように、銀行はAIを使って普段と違う支払いを数秒のうちに知らせ、電話会社は詐欺の電話とメッセージをふるい分け、セキュリティのチームはAIを使って警報をより速く仕分けます。
* **犯罪者を助けるAI**: FBIは、犯罪者がAIを使って、偽のSNSのプロフィール、声のまね、身分証明書、有名人や家族の映像を作り、被害者をだましていると報告しています。
* **両者をつなぐもの**: 両側が同じもとの技術を使うため、守り手は、それがどう悪用されうるかを予測し、自分たちが使うAIシステムを守るために、AIがどう働くかを理解しなければなりません。

### 3. セキュリティの専門家としてAIを学ぶ
守り手がすでに知っていることの上に築く:

* **CISSPの知識はAIに生かせる**: 最小権限、多層の防御、入力の確かめといった考え方はみなAIにあてはまります。たとえばAIG-004-1で紹介するように、入力の確かめは、プロンプト・インジェクションへの守りになります。
* **AIは間違えることも攻撃されることもあるが、守りは強くなっている**: アメリカ国立標準技術研究所のNIST AI 100-2e2025が分類するように、AIのシステムは自信をもって間違えることがあり、汚されたデータ、操作された入力、盗まれたモデルを通じて攻撃されることがあります。それでも、イギリスのAIセキュリティ研究所は2025年12月、新しいモデルの安全の決まりを広くすりぬける方法を専門家が見つけるのに、数分ではなく数時間かかるようになったと報告しました。ただし、どのモデルもまだ破ることができました。
* **守るAIの規則（提案）**: AIは、どのチームもひとりでは追いつけない速さで詐欺と攻撃を見つけるのを助けてかまいません。しかし、人のお金、口座、自由、安全に影響する決定は、訓練を受けた人の専門家が確かめ、組織はAIを取り入れたというだけの理由で有資格のセキュリティの人を減らさず、明日の守り手になる新しく来た人の育成に投資します。

### 4. AIの悪用から守る人々
熟練した守り手の必要が広がっている:

* **新しい脅威のための新しい役割**: AIを使った詐欺が増えるなかで、AIを理解する詐欺の分析者、AIのセキュリティの技術者、セキュリティの運用の担当者が、日本でもアメリカでも必要とされています。
* **雇う側は初心者に扉を開かなければならない**: 雇う側が経験者だけを採り、新しく来た人を育てる費用を惜しめば、AIセキュリティを学ぶ若い人は減り、将来、ますます賢くなるAIを監督できる熟練した人が足りなくなるかもしれません。今日初心者に投資することこそ、明日もAIを人の導きの下に保つ道です。
* **CISSPとAIセキュリティは一緒に働く**: CISSPのドメイン1はリスクとガバナンスを、ドメイン7はセキュリティの運用と詐欺の調査を扱い、AIセキュリティのドメイン1は、守り手がその知識を今のシステムにあてはめられるようにするAIの基本を加えます。

### 5. 結論
AIは今、守ることにもだますことにも使われる道具であり、すべてのセキュリティの守り手は、それがどう働くかをしっかり理解する必要があります。

未来のAIは、人のお金、口座、安全を守る助けになりながら、最後の決定は訓練を受けた人にまかせるものであるべきです。AIを見守る人を育てるのをやめる理由になってはなりません。AIがデータから型を学ぶことを理解し、モデルを価値のある資産と認め、同じ技術が守り手と犯罪者の両方に仕える様子を見て、今あるセキュリティの知識の上に築き、熟練した働き手を育てることが、守り手をその未来へ備えさせます。
