

- [ ] マクレミー曲線
	- [ ] フロントローディング
	- [ ] コンカレントエンジニアリング
- [ ] HOK
	- [ ] 北米最大の建設企業


- [ ] 19650に準拠とは？
- [ ] 建築業界は労働生産性が向上していない
- [ ] データ化は手紙からメールへではない
	- [ ] 情報共有の方法が更新されていない
- [ ] CALS(Computer-Aided Logistics Support Continuous Acquisition and Life-sycle Support)　1985
	- [ ] アメリカ国防総省の軍事産業から始まったそう非便の保守維持補給を効率化
	- [ ] オフコン（not パソコン）ベース
	- [ ] 紙だったものをデジタル化
- [ ] 日本、建設CALS/EC 1996 ~2010年までの基本構想
	- [ ] 共有統合されたデータベースからいつでもどの段階のデータでもプルする
	- [ ] SXF(2次元ファイルフォーマット)を開発、DXFをベースに開発
		- [ ] DXFは全てのソフトウェアでは読み取れない、寸法線など
			- [ ] 全てのオブジェクトを線と文字に分解
- [ ] IAI(International Alliance for Interoperability)が北米でスタート 1995
	- [ ] パソコンベース
- [ ] BIM
	- [ ] 情報の集約
	- [ ] 各ドメインからのアクセスして共有
	- [ ] 従来との違い
		- [ ] それぞれのアセットが個別の静的な役割しか持たず関連しない
		- [ ] 線,文字 -> オブジェクト,パラメトリック
		- [ ] 図面 -> オブジェクト
	- [ ] 価値
		- [ ] マルチデバイス
		- [ ] データの一元化
			- [ ] 関係者間のデータ活用
			- [ ] プロセスの自動化
			- [ ] 工数の削減
				- [ ] 異なるソフトウェアによる手戻り
			- [ ] 効率化
- [ ] BIMガイドライン
	- [ ] 国際標準　ISO19650-1,2
		- [ ] BS/PAS1192（イギリス）をベースにISO化
		- [ ] ISO19650-1 一般的な概念と定義
		- [ ] ISO19650-2 計画建設段階の活動
	- [ ] 国内標準
		- [ ] National BIM Standards(USA)
		- [ ] Common BIM Requirements(フィンランド)
		- [ ] BIM Guide(シンガポール)
		- [ ] NATSPEC BIM(オーストラリア)
	- [ ] 企業ガイドライン
- [ ] ISO19650-1
	- [ ] ステージ０
		- [ ] 紙ベース
	- [ ] ステージ１
		- [ ] 3Dベース
	- [ ] ステージ2
		- [ ] 重ね合わせモデルによる干渉チェック
	- [ ] ステージ3
		- [ ] オブジェクトベースのプロパティデータの共有、運用
			- [ ] クエリ、モデル、情報管理技術
- [ ] ISO19650情報ライフサイクル
	- [ ] 発注者
		- [ ] EIR Exchange Information Requirement 
			- [ ] 日本はEmployer's Information Requirements(国土交通省BIMガイドラインより)
			- [ ] PIR,AIRをまとめたもの
			- [ ] 業務
				- [ ] プロジェクト内容
			- [ ] 管理
				- [ ] 交換方法と役割、責任
				- [ ] 品質管理方法
				- [ ] コミュニケーションプロセス
			- [ ] 技術
				- [ ] モデル構造
				- [ ] データフォーマット
				- [ ] LOD
				- [ ] CDE策定
		- [ ] OIR Organizational Information Requirement
			- [ ] 施設の管理、運用方法に必要な要件
			- [ ] PIR  Project Information Requirement
				- [ ] 施工された建築物に必要な機能、スペースなどの要件、仕様
			- [ ] AIR Asset Information Requirement
				- [ ] 施工後の資産管理の要件、仕様
				- [ ] 管理、営利、技術の観点
				- [ ] 形状データ
					- [ ] 寸法
				- [ ] 非形状データ
					- [ ] プロパティ
					- [ ] 属性値
					- [ ] メーカー名
				- [ ] ドキュメントデータ
					- [ ] 説明書などのPDF
	- [ ] BEP BIM Execution Plan
		- [ ] EIR,PIR,AIRを達成するため誰がどの役割か
		- [ ] BIMの成果物を策定
		- [ ] テンプレートから作成
			- [ ] BIM Project Planning Guid (ペンシルバニア大学)
	- [ ] PIM Project Information Model
		- [ ] 実際のプロジェクトの中で作られていくデータ
		- [ ] PIRと対応
	- [ ] AIM Asset Information Model
		- [ ] PIMから竣工後に資産管理のために必要なデータにまとめる
		- [ ] AIRと対応

- [ ] 詳細度
	- [ ] LOD　モデルの詳細度
		- [ ] 各LODの詳細度に規定はない、プロジェクトごとに決められる
			- [ ] 目安としてアメリカBIMフォーラムの参考物件(https://bimforum.org/resource/lod-level-of-development-lod-specification/)
		- [ ] LoG Level of Geometric
			- [ ] 形状の詳細度
		- [ ] LoI Level of information
			- [ ] 寸法や材質、メーカー名
	- [ ] LOIN Level Of Infomation Need
		- [ ] 策定段階でBIMには未実装
		- [ ] 資産管理のためLoDとは異なる組み合わせが必要
		- [ ] ドキュメント
			- [ ] 取扱説明書
- [ ] 国内におけるBIMガイドライン
	- [ ] 国土交通省BIMガイドライン
	- [ ] 設計三会BIMガイドライン


- [ ] IFC
	- [ ] フォーマットが公開されている
		- [ ] FBXなどはフォーマットが公開されていない
		- [ ] IFC-SPF(.ifc)
			- [ ] EXPRESSデータモデリング言語
		- [ ] IFC-XML(.ifcxml)
			- [ ] Extensible Markup Language
		- [ ] IFC-ZIP(.ifczip)
		- [ ] 
		- [ ] RDFトリプル言語形式(.ttl,ifcOWL)
		- [ ] RDFXML形式(.rdf,ifcOWL)
	- [ ] 国際標準のデータベース構造定義
		- [ ] 形状
		- [ ] 属性情報
	- [ ] 後方互換性を持つ
		- [ ] IFCをサポートしたソフトでは全てのバージョンのIFCを開くことができる
		- [ ] IFC4に対応のソフトにIFC5を読み込ませるとエラーは起きる
	- [ ] 2x3 TC1からISO化
	- [ ] IFC4 ADD2TC1
	- [ ] IFC5 = IFC4.3
	- [ ] プロセスの共通化
	- [ ] 標準化
	- [ ] AIMのドキュメントをアタッチ可能
	- [ ]   分類体系コードを指定
		- [ ] Uniclass2015
			- [ ] Ac
			- [ ] Co
			- [ ] SL
			- [ ] EN
				- [ ] EF
				- [ ] Ss
				- [ ] Pr
	- [ ] IFCデータ連携
		- [ ] 
		- [ ] ユースケース
			- [ ] 参照
				- [ ] 形状確認
				- [ ] 編集は可能
			- [ ] 確認
				- [ ] プロパティ、カスタマイズ可能
			- [ ] 解析
			- [ ] 調整
- [ ] IDM Information Delivery Manual
	- [ ] BIMデータシナリオに基づきデータ連携のプロセスと情報を明文化
		- [ ] プロセスマップ
			- [ ] BPMN(Buisiness Process Model and Notation)により作成(https://www.sparxsystems.jp/products/EA/tech/BPMN.htm)
		- [ ] 情報交換要件
			- [ ] 情報項目やデータ型を定義 = DBテーブル設計
- [ ] MVD Model View Definition
	- [ ] IDMに基づきIFCのサブセット定義したドキュメント
		- [ ] XMLデータ集(mvdxml)
	- [ ] MVDコンセプト(ex: Reference View)の単位でまとめられる
	- [ ] 各ベンダーがMVDコンセプトを機能として実装

- [ ] bsDD buildingSMARTデータディクショナリ
	- [ ] 国際標準化機構(IFD)に準拠
	- [ ] 他言語への登録されたキーワードでのプロパティ定義を翻訳
- [ ] BCF BIM Collaboration Format
	- [ ] オーサライゼーションソフトへのドキュメント
		- [ ] 問題内容
		- [ ] カメラ位置
		- [ ] 履歴...



- [ ] 情報管理での注意点
	- [ ] ハードクラッシュ
		- [ ] 重ね合わせモデルの干渉
	- [ ] ソフトクラッシュ
		- [ ] メンテナンススペースの欠如
	- [ ] 過失クラッシュ
		- [ ] 壁などが重なっているなどで数量計算がエラー

- [ ] NBS
	- [ ] 


- [ ] CDE Common Data Environment
	- [ ] OpenCDE 主にAPIで
	- [ ] bimcloud(archicad)
	- [ ] Catenda(鹿島)
	- [ ] 非公開　作業ドメイン内でのみ共有(ACC)
	- [ ] 関係者へ共有　バリデーションをクリア
	- [ ] 公開　交換ポイント,発注者との打ち合わせなど
	- [ ] アーカイブ　

- [ ] IFC活用事例
- [ ] 維持管理向けBIMモデル
- [ ] AIM作成のための IFC編集ツール
	- [ ] オーサリングツールではモデルの頂点を間引く機能がない
		- [ ] simplebim



- [ ] BuildingSMART
	- [ ] BSJは1996〜
	- [ ] IAIが前身
	- [ ] 民間団体
	- [ ] 組織構成
		- [ ] インターナショナルカウンシル
		- [ ] ボード
			- [ ] チャプター(Chapters:支部)
				- [ ] ドメイン

RXコンソーシアム
維持管理BIM活用



3分法
ツリーとネットワーク構造
作る/使う
空間台帳としてのBIM

========================
フィンランドは国内での建設産業が手薄ー＞ヨーロッパ内プロジェクトへ参加
建設RXコンソーシアム->維持管理BIM

国土交通省はPlatauのMVDを作成しているがベンダーは実装していない


4.3でインフラがSIO認証取得(2024/01/)

buildingSMARTのawardsにCDEの例示

不動産業界でのEIRを作成中
リトルBIM
ビッグBIM　他ドメインと
OpenBIM
ClosedBIM


OpenCDEとClosedCDEの違い
施設管理台帳
不動産業界で管理するための標準EIRがまとめ段階

標準BEPの作成

国土交通省　BIM加速化事業
建築確認のIFCで国土交通省が統合していく

ヘルメルト変換

設計図面は写真データに置き換えてきた


ワンモデルだと具体的にどんな問題があるのか->重い
だけでなく設計BIMと設備BIMとの取り合いは新規作成することがベター

rebro
mainmanager
simplebim

エクセルのテンプレート(Cobieなど)で自動的にプロパティ編集

==設計プロセス図==


施設管理台帳とは？
不動産IDとは？