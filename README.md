# AI-Guardian-Concept

## Guardian AI Versus Criminal AI — Learning AI Security to Protect People From Fraud and Cyberattacks

AI now sits on both sides of the fight against fraud and cyberattacks. Criminals use it to clone voices, fake videos, and write convincing scam messages, while banks, phone carriers, and security teams use it to stop fraud in real time. This repository is a study series written while preparing for ISC2's new AI security certification. Each paper contrasts **guardian AI**, which protects people, with **criminal AI**, which is misused to harm them, using real fraud and cyberattack trends from Japan and the United States.

## How the Series Is Organized

The series follows a spiral learning path: every level covers all six domains of the AI security certification outline, and each topic returns at a deeper level.

| Level | Sets | Papers | Focus |
| :--- | :--- | :--- | :--- |
| Beginner | AIG-001 to AIG-010 | 60 | What AI is, how it is attacked, and the basics of protecting it |
| Intermediate | AIG-011 to AIG-020 | 60 | How defenses are designed and operated |
| Advanced | AIG-021 to AIG-030 | 60 | Scenario-based judgment for real incidents and decisions |

Each set contains one main paper (`-0`) and five deep-dive papers (`-1` to `-5`). Every paper is written in English followed by Japanese.

## Guiding Principles

* **People make the final decisions.** AI may detect, filter, and recommend, but decisions that affect people's money, accounts, freedom, or safety are confirmed by trained humans.
* **AI should strengthen people, not replace them.** Time saved by AI is reinvested in investigation, protection, and training rather than in cutting qualified staff.
* **Open the door to beginners.** Employers who train newcomers, instead of hiring only experienced people, keep young people motivated to learn AI and ensure there will be enough skilled humans to oversee AI in the future.
* **Defense first.** Criminal uses of AI are described only to explain how they are detected and stopped.
* **Built on real standards.** Papers draw on NIST AI 100-2e2025, the NIST AI Risk Management Framework, ISO/IEC 42001, CISSP domains, and published data from public agencies.

## Technical Paper Index

| No. | Title | Focus Area |
| :--- | :--- | :--- |
| AIG-001 | AI Basics for Security Defenders | Why Every Defender Must Understand the Technology That Both Protects and Deceives |
| AIG-001-1 | Types of AI and the AI Ecosystem | Knowing Which Kind of AI You Are Protecting and Who Is Responsible for It |
| AIG-001-2 | How Machines Learn | Supervised, Unsupervised, and Reinforcement Learning Through the Eyes of a Fraud Defender |
| AIG-001-3 | Neural Networks and Deep Learning | How Layers of Simple Math Learn to Recognize Faces, Voices, and Fraud |
| AIG-001-4 | The Hardware Behind AI | Processors, Accelerators, and Devices That Run AI and Why They Need Protection |
| AIG-001-5 | AI on the Side of Defenders | How Guardian AI Helps Stop Fraud and Cyberattacks While People Stay in Charge |

## Related Repositories

* [CySA-Study-Notes](https://github.com/KokiSecurityLab/CySA-Study-Notes)
* [Space-Cyber-Police-Concept](https://github.com/KokiSecurityLab/Space-Cyber-Police-Concept)

---
# AI-Guardian-Concept（日本語）

## 守るAIと犯罪のAI — 詐欺とサイバー攻撃から人を守るためにAIセキュリティを学ぶ

AIは今、詐欺とサイバー攻撃との戦いの両側にいます。犯罪者はAIを使って声をまね、動画を偽り、もっともらしい詐欺のメッセージを書き、一方で銀行、電話会社、セキュリティのチームは、AIを使ってその場で詐欺を止めています。このリポジトリは、ISC2の新しいAIセキュリティ認定に向けて勉強しながら書いている学習のシリーズです。それぞれの論文は、日本とアメリカで実際に起きている詐欺とサイバー攻撃の動きを材料に、人を守る**守るAI**と、人を傷つけるために悪用される**犯罪のAI**を比べます。

## シリーズの組み立て

このシリーズは、らせん型の学びの道すじに沿っています。どのレベルでもAIセキュリティ認定の試験範囲の6つのドメインをすべて扱い、それぞれのテーマが、より深いレベルでもう一度出てきます。

| レベル | セット | 論文の数 | 中心 |
| :--- | :--- | :--- | :--- |
| 初級 | AIG-001〜AIG-010 | 60 | AIとは何か、どう攻撃されるか、守りの基本 |
| 中級 | AIG-011〜AIG-020 | 60 | 守りをどう設計し、どう運用するか |
| 上級 | AIG-021〜AIG-030 | 60 | 本物の事案と決定のための、場面にもとづく判断 |

それぞれのセットには、中心の論文（`-0`）1本と、くわしく掘り下げる論文（`-1`〜`-5`）5本があります。どの論文も、英語のあとに日本語が続きます。

## 大切にしている考え方

* **最後の決定は人が下す。** AIは見つけ、ふるい分け、勧めることができますが、人のお金、口座、自由、安全に関わる決定は、訓練を受けた人が確かめます。
* **AIは人を置きかえるのではなく、人を強くするべき。** AIが生んだ時間は、有資格の人を減らすことではなく、調査、保護、育成に投資し直されます。
* **初心者に扉を開く。** 経験者だけを採るのではなく、新しく来た人を育てる雇い主は、若い人がAIを学ぶ意欲を保ち、将来AIを監督できる熟練した人が十分にいるようにします。
* **守りが先。** AIの犯罪での使われ方は、それをどう見つけて止めるかを説明するためだけに書きます。
* **本物の基準にもとづく。** 論文は、NIST AI 100-2e2025、NISTのAIリスク管理フレームワーク、ISO/IEC 42001、CISSPのドメイン、公的機関が公表したデータにもとづいています。

## 論文の一覧

| 番号 | タイトル | 中心となる内容 |
| :--- | :--- | :--- |
| AIG-001 | セキュリティの守り手のためのAIの基本 | 守ることにも、だますことにも使われる技術を、すべての守り手が理解しなければならない理由 |
| AIG-001-1 | AIの種類とAIをとりまく仕組み | 守っているのがどんな種類のAIで、誰がそれに責任を持つのかを知る |
| AIG-001-2 | 機械はどう学ぶか | 詐欺の守り手の目で見る、教師あり学習、教師なし学習、強化学習 |
| AIG-001-3 | ニューラルネットワークと深層学習 | 簡単な計算の層が、顔、声、詐欺を見分けることを学ぶしくみ |
| AIG-001-4 | AIを動かすハードウェア | AIを動かす処理装置、加速装置、機器と、それらに守りが要る理由 |
| AIG-001-5 | 守る側のAI | 人が責任者であり続けながら、守るAIが詐欺とサイバー攻撃を止めるのを助けるしくみ |

## 関連するリポジトリ

* [CySA-Study-Notes](https://github.com/KokiSecurityLab/CySA-Study-Notes)
* [Space-Cyber-Police-Concept](https://github.com/KokiSecurityLab/Space-Cyber-Police-Concept)
