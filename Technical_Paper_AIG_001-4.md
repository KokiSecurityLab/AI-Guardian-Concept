# AI Guardian AIG-001-4

## The Hardware Behind AI — Processors, Accelerators, and Devices That Run AI and Why They Need Protection

### Summary Digest
AI runs on physical hardware, and that hardware shapes both what AI can do and how it can be attacked. Training large models requires thousands of specialized processors working together in data centers, while running a trained model, called inference, can happen in the cloud, in a company's own servers, or directly on a phone or laptop. General-purpose central processing units handle many tasks, graphics processing units perform the massive parallel math that neural networks need, and other AI accelerators are designed specifically for machine learning.

On-device AI matters for fraud defense: phones and computers can now analyze suspicious calls, messages, and links locally, without sending private data to the cloud. In Japan, where the National Police Agency reported that police impersonation scams caused about 100.5 billion yen in losses in 2025, and in the United States, where adults aged 60 and older reported $7.7 billion in internet crime losses, protective AI running on everyday devices can reach people at the moment a scam begins.

Hardware also brings risks: stolen chips, compromised firmware, and shared computing environments can expose models and data.

This paper, prepared while studying for ISC2's new AI security certification, applies CISSP Domains 3 and 7 and AI security Domain 1 (topic 1.1, AI hardware) to the hardware behind AI. It explains the main types of AI hardware, where AI runs, and why people must protect the physical foundation of AI.

---
### 1. Main Types of AI Hardware
Different Processors for Different Work:

* **Central Processing Units**: CPUs handle general computing tasks well and can run smaller models, but they are slow for training large neural networks.
* **Graphics Processing Units**: GPUs perform thousands of calculations at once, which suits the matrix math in neural networks described in AIG-001-3, making them the main engine for AI training and large-scale inference.
* **Specialized AI Accelerators**: Chips designed only for machine learning, including neural processing units in phones and laptops, run AI efficiently while using less power.

### 2. Where AI Runs
Cloud, On-Premises, and On-Device:

* **Cloud Data Centers**: Most large models are trained and served from cloud data centers, where security depends on shared responsibility between providers and customers, connecting to AIG-001-1.
* **On-Premises Servers**: Some organizations run AI in their own facilities to keep sensitive data under direct control, which requires strong physical and network security, as discussed in AIG-008-2.
* **On-Device AI**: Phones and computers can analyze calls, texts, and links locally, helping protect people from scams quickly while keeping personal data on the device.

### 3. Hardware Security Risks for AI
Protecting the Physical Foundation:

* **Shared Hardware Can Leak Data**: When many customers share the same processors, weaknesses in isolation or side channels could expose data or model information, which is why confidential computing protects data while it is being processed, and protection is being upgraded quickly: in December 2026, after AI developers responsibly reported weaknesses that unreleased models had found in some current cryptography, the US National Security Agency urged a faster move to post-quantum cryptography, a change that will take years.
* **Firmware and Supply Chain Threats**: Compromised firmware or counterfeit components could undermine every model that runs on the hardware, consistent with supply chain concerns in the US NIST AI 100-2e2025.
* **Proposed AI Hardware Protection Rule**: Organizations may use cloud, on-premises, and on-device AI hardware, but they document where each model and dataset runs, require physical security, verified firmware, and workload isolation for systems handling sensitive data, and assign accountable people to approve where high-value models and data may be processed.

### 4. People Who Secure AI Infrastructure
Hardware Knowledge Is a Security Strength:

* **Infrastructure Security Specialists**: Professionals who understand processors, data centers, and device security keep AI's physical foundation trustworthy.
* **A Hopeful Field That Needs New People**: As AI moves into phones, cars, factories, and homes, people who can secure AI hardware will be needed everywhere, far more than today's experienced workforce can supply without training new entrants.
* **CISSP and AI Security Work Together**: CISSP Domain 3 covers secure hardware, cryptography, and physical security, Domain 7 covers operating secure facilities, and AI security Domain 1 explains the AI hardware those controls protect.

### 5. Conclusion
AI depends on CPUs, GPUs, and specialized accelerators running in clouds, company servers, and personal devices, and each location needs protection.

The AI hardware of the future should protect data even while it is being processed and be ready to switch to stronger cryptography quickly, and it must never become a hidden weak point beneath otherwise careful AI. Understanding different processors, choosing where AI runs with security in mind, using on-device AI to protect people privately, guarding against hardware and supply chain risks, and developing infrastructure security specialists keep the foundation of AI trustworthy.

---
# AIガーディアン AIG-001-4

## AIを動かすハードウェア — AIを動かす処理装置、加速装置、機器と、それらに守りが要る理由

### サマリー・ダイジェスト
AIは物理的なハードウェアの上で動き、そのハードウェアは、AIに何ができるかと、それがどう攻撃されうるかの両方を形づくります。大きなモデルを学習させるには、データセンターで一緒に働く何千もの専用の処理装置が要りますが、学習したモデルを動かすこと、つまり推論は、クラウドでも、会社自身のサーバーでも、電話やノートパソコンの上でも行えます。汎用の中央処理装置（CPU）は多くの仕事をこなし、画像処理装置（GPU）はニューラルネットワークが必要とする大量の同時の計算を行い、ほかのAIの加速装置は機械学習のためだけに設計されています。

機器の上で動くAIは、詐欺の守りにとって大切です。電話とコンピュータは今、個人のデータをクラウドに送らずに、疑わしい電話、メッセージ、リンクをその場で分析できます。警察庁が、ニセ警察詐欺によって2025年に約1005億円の被害が出たと報告した日本でも、60歳以上の大人が77億ドルのインターネット犯罪の被害を報告したアメリカでも、毎日の機器の上で動く守るAIは、詐欺が始まったその瞬間に人に届くことができます。

ハードウェアはリスクももたらします。盗まれた半導体、侵害されたファームウェア、共有の計算の環境は、モデルとデータをさらすことがあります。

本論文は、ISC2の新しいAIセキュリティ認定に向けて勉強しながらまとめたもので、CISSPのドメイン3と7、そしてAIセキュリティのドメイン1（項目1.1、AIのハードウェア）を、AIを動かすハードウェアに適用します。AIのハードウェアの主な種類、AIがどこで動くかを説明し、人がAIの物理的な土台を守らなければならない理由を示します。

---
### 1. AIのハードウェアの主な種類
違う仕事のための違う処理装置:

* **中央処理装置（CPU）**: CPUは一般の計算の仕事をうまくこなし、小さなモデルを動かせますが、大きなニューラルネットワークの学習には遅すぎます。
* **画像処理装置（GPU）**: GPUは何千もの計算を一度に行い、AIG-001-3で述べたニューラルネットワークの行列の計算に向いているため、AIの学習と大きな規模の推論の主なエンジンになっています。
* **専用のAIの加速装置**: 電話とノートパソコンの中のニューラル処理装置を含む、機械学習のためだけに設計された半導体は、少ない電力でAIを効率よく動かします。

### 2. AIがどこで動くか
クラウド、自社の設備、機器の上:

* **クラウドのデータセンター**: AIG-001-1につながるように、ほとんどの大きなモデルはクラウドのデータセンターで学習され、そこから提供されており、セキュリティは提供者と顧客の間の分かち合う責任にかかっています。
* **自社の設備のサーバー**: AIG-008-2で述べるように、機密のデータを直接の管理の下に置くために自社の設備でAIを動かす組織もあり、強い物理とネットワークのセキュリティが要ります。
* **機器の上のAI**: 電話とコンピュータは、通話、メッセージ、リンクをその場で分析でき、個人のデータを機器の上に置いたまま、人を詐欺からすばやく守るのを助けます。

### 3. AIのためのハードウェアのセキュリティのリスク
物理的な土台を守る:

* **共有のハードウェアはデータを漏らすことがある**: 多くの顧客が同じ処理装置を共有するとき、分離の弱さやサイドチャネルがデータやモデルの情報をさらすことがあり、そのため、処理されている最中のデータを守るコンフィデンシャル・コンピューティングがあります。守りはすばやく新しくなっています。2026年12月、まだ公開していないAIが今の暗号の一部に弱点を見つけたことをAIの開発者が責任をもって報告したあと、アメリカの国家安全保障局は、耐量子計算機暗号への移行を急ぐよう求めました。ただし、この移行には何年もかかります。
* **ファームウェアと供給網の脅威**: 侵害されたファームウェアや偽の部品は、そのハードウェアの上で動くすべてのモデルを損なうことがあります。これはアメリカ国立標準技術研究所のNIST AI 100-2e2025の供給網の心配と同じ趣旨です。
* **AIのハードウェアの保護の規則（提案）**: 組織は、クラウド、自社の設備、機器の上のAIのハードウェアを使ってかまいません。しかし、それぞれのモデルとデータの集まりがどこで動くかを記録し、機密のデータを扱うシステムには、物理的なセキュリティ、確かめられたファームウェア、処理の分離を求め、価値の高いモデルとデータをどこで処理してよいかを承認する説明責任のある人を割り当てます。

### 4. AIの基盤を守る人々
ハードウェアの知識はセキュリティの強み:

* **基盤のセキュリティの専門家**: 処理装置、データセンター、機器のセキュリティを理解する専門家は、AIの物理的な土台を信頼できるものに保ちます。
* **新しい人を必要とする希望のある分野**: AIが電話、車、工場、家へと広がるにつれ、AIのハードウェアを守れる人はどこでも必要とされ、それは新しく入る人を育てなければ、今の経験者だけではとても足りない数です。
* **CISSPとAIセキュリティは一緒に働く**: CISSPのドメイン3は安全なハードウェア、暗号、物理的なセキュリティを、ドメイン7は安全な設備の運用を扱い、AIセキュリティのドメイン1は、それらの管理策が守るAIのハードウェアを説明します。

### 5. 結論
AIは、クラウド、会社のサーバー、個人の機器の中で動くCPU、GPU、専用の加速装置にかかっており、それぞれの場所に守りが要ります。

未来のAIのハードウェアは、処理している最中もデータを守り、より強い暗号へすばやく切りかえられるものであるべきです。ほかはていねいに守られたAIの足もとで、かくれた弱点になってはなりません。違う処理装置の役割を理解し、セキュリティを考えてAIが動く場所を選び、機器の上のAIでプライバシーを守りながら人を守り、ハードウェアと供給網のリスクから守り、基盤のセキュリティの専門家を育てることで、AIの土台は信頼できるものに保たれます。
