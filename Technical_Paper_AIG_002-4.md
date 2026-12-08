# AI Guardian AIG-002-4

## Fine-Tuning and Model Customization — Teaching a Model New Skills While Protecting Its Integrity

### Summary Digest
Most organizations do not build large language models from scratch. They start with a pre-trained model and customize it through fine-tuning, which means training it further on a smaller set of their own examples. A bank might fine-tune a model to sort customer messages into fraud categories, or a phone carrier might teach a model the styles of scam messages common in Japan and the United States.

Fine-tuning is powerful, but it changes the model itself, so mistakes or tampering become part of every future answer. The OWASP Top 10 for LLM Applications lists data and model poisoning and supply chain weaknesses among its main risks, and the US NIST AI 100-2e2025 describes how poisoned training data can create hidden failures or backdoors. Criminals also customize openly available models, sometimes to strip away safety behavior, which is one reason AI-related fraud reached nearly $900 million in reported U.S. losses in 2025.

For defenders, the question is how to gain the benefits of customization while keeping training data, model files, and safety behavior trustworthy.

This paper, prepared while studying for ISC2's new AI security certification, applies CISSP Domains 8 and 1 and AI security Domain 1 (topic 1.2, how generative AI is built and adapted) to fine-tuning. It explains what fine-tuning is, when to choose it, and how to protect a customized model.

---
### 1. What Fine-Tuning Is
Building on a Pre-Trained Model:

* **Pre-Training Builds General Ability**: Large models first learn from huge amounts of general data, an expensive process carried out by a small number of developers, as introduced in AIG-001-2.
* **Fine-Tuning Adds Specific Skills**: An organization trains the model further on its own examples, such as labeled scam messages or past fraud cases, so it performs better on one task.
* **Lighter Methods Change Only Part of the Model**: Techniques that add small adapter layers update only a fraction of the weights, making customization cheaper but creating new files that must be tracked and protected.

### 2. Choosing Between Prompting, RAG, and Fine-Tuning
The Right Tool for the Job:

* **Prompting Changes Instructions**: Use prompts, covered in AIG-002-2, when the model already has the skill and only needs clear direction.
* **RAG Adds Knowledge**: Use retrieval, covered in AIG-002-3, when the model needs current facts or internal documents that change often.
* **Fine-Tuning Changes Behavior**: Use fine-tuning when the model must consistently follow a style, format, or classification task, keeping in mind that each new version must be tested and approved before use.

### 3. Protecting the Customized Model
Integrity From Data to Deployment:

* **Poisoned Training Examples Create Hidden Problems**: If attackers insert mislabeled or specially crafted examples, a fine-tuned fraud model may learn to ignore certain scams, a risk NIST AI 100-2e2025 describes as poisoning.
* **Customization Can Weaken Safety, and Verification Is Improving**: Fine-tuning may unintentionally reduce a model's refusal of harmful requests, and copies with their safety removed circulate among criminals, so defenders re-test safety after every change, and since 2025 the Open Source Security Foundation's Model Signing version 1.0 has let organizations check that a downloaded model came from the expected source and was not changed.
* **Proposed Fine-Tuning Integrity Rule**: Fine-tuning data comes only from approved, recorded sources and is reviewed before use; base models and adapters are downloaded from verified sources with checked signatures or hashes; every fine-tuned version is tested for accuracy and safety and approved by its human owner before release; and earlier versions are kept so the organization can roll back.

### 4. People Who Customize AI Responsibly
Skilled Hands on the Training Process:

* **Data Labelers, Engineers, and Reviewers**: Fine-tuning depends on people who prepare accurate examples, run training securely, and check results before release.
* **Labeling Is Where Many Careers Begin**: Careful labeling and review of examples is work beginners can do well with guidance, so employers who train newcomers here improve data quality today and grow the model supervisors of tomorrow.
* **CISSP and AI Security Work Together**: CISSP Domain 8 covers secure development and change management, Domain 1 covers supply chain risk, and AI security Domain 1 explains fine-tuning as one way generative AI is adapted.

### 5. Conclusion
Fine-tuning lets organizations shape a general model into a specialist, but it also creates new data, new files, and new chances for poisoning or weakened safety.

The customized AI of the future should be built only from verified models and approved data, tested for safety after every change, and easy to roll back; it must never become a version whose safety quietly disappeared during training. Knowing when to use prompting, retrieval, or fine-tuning, protecting training data and model files, verifying downloaded models, keeping rollback versions, and growing careful people who label and review data lead toward that future.

---
# AIガーディアン AIG-002-4

## 追加の学習（ファインチューニング）とモデルの調整 — モデルに新しい技能を教えながら、その完全さを守る

### サマリー・ダイジェスト
ほとんどの組織は、大規模言語モデルを一から作るわけではありません。前もって学習されたモデルから始め、それをファインチューニング、つまり自分たちの小さな例の集まりでさらに学習させることで調整します。銀行なら、客のメッセージを詐欺の種類に仕分けるようにモデルを追加で学習させるかもしれませんし、電話会社なら、日本とアメリカでよくある詐欺のメッセージの書きぶりをモデルに教えるかもしれません。

ファインチューニングは力強いものですが、モデルそのものを変えるため、まちがいや不正な書きかえは、これから先のすべての答えの一部になってしまいます。OWASPのLLMアプリケーションのトップ10は、データとモデルの汚染、そして供給の鎖の弱点を、おもなリスクに挙げ、アメリカ国立標準技術研究所のNIST AI 100-2e2025は、汚された学習データがどのようにかくれた失敗や裏口を生みうるかを述べています。犯罪者も、だれでも手に入るモデルを調整し、ときには安全のためのふるまいをはぎ取ります。これは、AIに関係する詐欺が、2025年にアメリカで報告された被害で約9億ドルに達した理由のひとつです。

守り手にとっての問いは、学習データ、モデルのファイル、安全のふるまいを信頼できるものに保ちながら、どう調整の利点を得るかです。

本論文は、ISC2の新しいAIセキュリティ認定に向けて勉強しながらまとめたもので、CISSPのドメイン8と1、そしてAIセキュリティのドメイン1（項目1.2、生成AIがどう作られ調整されるか）を、ファインチューニングに適用します。ファインチューニングとは何か、いつそれを選ぶか、調整したモデルをどう守るかを説明します。

---
### 1. ファインチューニングとは何か
前もって学習されたモデルの上に積み上げる:

* **事前の学習が一般的な力を作る**: AIG-001-2で紹介したように、大きなモデルはまず、ばく大な量の一般的なデータから学びます。これは、少数の開発者が行う、お金のかかる工程です。
* **ファインチューニングは特定の技能を加える**: 組織は、ラベルのついた詐欺のメッセージや過去の詐欺の事例といった自分たちの例で、モデルをさらに学習させます。それによって、モデルはひとつの仕事をよりうまくこなせるようになります。
* **軽い方法はモデルの一部だけを変える**: 小さな追加の層（アダプター）を加える技術は、重みのごく一部だけを更新します。これは調整を安くしますが、追跡し守らなければならない新しいファイルを生みます。

### 2. 指示、RAG、ファインチューニングのどれを選ぶか
仕事に合った道具:

* **指示は命令を変える**: モデルがすでにその技能を持っていて、はっきりした方向づけだけが要るときは、AIG-002-2で扱った指示（プロンプト）を使います。
* **RAGは知識を加える**: モデルが、最新の事実や、よく変わる組織の中の文書を必要とするときは、AIG-002-3で扱った検索を使います。
* **ファインチューニングはふるまいを変える**: モデルが、決まった書きぶり、形、分類の仕事にいつも従わなければならないときは、ファインチューニングを使います。そのとき、新しい版はどれも、使う前に試され承認されなければならないことを忘れないようにします。

### 3. 調整したモデルを守る
データから本番までの完全さ:

* **汚された学習の例はかくれた問題を生む**: 攻撃者がまちがったラベルの例や特別に作った例を入れると、追加で学習した詐欺のモデルは、ある種の詐欺を無視するよう学んでしまうかもしれません。NIST AI 100-2e2025は、これを汚染と呼ぶリスクとして述べています。
* **調整は安全を弱めることがあるが、確かめる方法は進んでいる**: ファインチューニングは、思いがけず、害のある依頼をモデルが断る力を弱めることがあり、安全を取りのぞかれた写しは犯罪者のあいだで出回っています。だから守り手は、変更のたびに安全を試し直します。そして2025年からは、オープンソース・セキュリティ財団のモデル署名のバージョン1.0によって、ダウンロードしたモデルが予定どおりの出どころから来て、書きかえられていないことを、組織が確かめられるようになりました。
* **ファインチューニングの完全さの規則（提案）**: ファインチューニングのデータは、認められ記録された出どころからだけ取り、使う前に確かめます。土台のモデルとアダプターは、確かめた出どころから、署名やハッシュを確認してダウンロードします。追加で学習したすべての版は、正確さと安全を試され、出す前に人の持ち主が承認します。そして、組織が元に戻せるよう、前の版は残しておきます。

### 4. 責任を持ってAIを調整する人々
学習の工程にたずさわる熟練した人の手:

* **データにラベルをつける人、技術者、確認者**: ファインチューニングは、正確な例を用意し、安全に学習を進め、出す前に結果を確かめる人にかかっています。
* **ラベルづけは多くの仕事の始まりの場所**: 例にていねいにラベルをつけて確かめることは、初心者が指導を受ければうまくできる仕事です。だから、ここで新しく来た人を育てる雇い主は、今日のデータの質を高め、明日のモデルの監督者を育てます。
* **CISSPとAIセキュリティは一緒に働く**: CISSPのドメイン8は安全な開発と変更の管理を、ドメイン1は供給の鎖のリスクを扱い、AIセキュリティのドメイン1は、生成AIを調整する方法のひとつとして、ファインチューニングを説明します。

### 5. 結論
ファインチューニングは、組織が一般的なモデルを専門家へと形づくることを可能にしますが、新しいデータ、新しいファイル、そして汚染や安全の弱まりの新しい機会も生みます。

未来の調整されたAIは、確かめたモデルと認められたデータだけから作られ、変更のたびに安全を試され、かんたんに元に戻せるものであるべきです。学習のあいだに、だまって安全が消えてしまった版になってはなりません。指示、検索、ファインチューニングをいつ使うかを知り、学習データとモデルのファイルを守り、ダウンロードしたモデルを確かめ、元に戻せる版を残し、データにラベルをつけて確かめるていねいな人を育てることが、その未来へつながります。
