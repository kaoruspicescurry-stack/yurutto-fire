# ゆるっとFIRE コンテンツパイプライン

このリポジトリは、YouTube動画「ゆるっとFIRE」の構成案を自動生成するコンテンツ制作パイプラインの成果物を格納しています。
コメント分析および動画構造の逆解析を用いて、視聴者インサイトに即した構成案を導き出しました。

## 参考動画リンク一覧
1. [【完全攻略】庶民が人生をイージーモードにする為にやるべきことTOP5 〜資本主義ゲーム of 定石〜](https://youtu.be/ZNZdEU_qnSk?si=N_kn9vw7F5PqSp3H)
2. [【残酷な真実】この金額を超えたら人生イージーモード確定！貯金額別の人生の難易度を解説](https://youtu.be/DlDmyAj83RI?si=xfSF0lMDt-Keqi19)
3. [【コレが真実】正直、貯金3000万円あればもう人生イージーモードですw](https://youtu.be/mEEZdmMuFjA?si=JjvedzVwukkrsM6U)
4. [資産6000万を貯めると人生がイージーモードになる。これが資本主義のバグだ【投資アニメ】](https://youtu.be/fidm_iKUvek?si=hEdo-IJpLg2BMLvc)

## パイプライン成果物
* **[ゆるっとFIRE_構成案.md](ゆるっとFIRE_構成案.md)**: 完成した動画タイトル、サムネイル、パート構成案。
* **[ゆるっとFIRE_pipeline_report.md](ゆるっとFIRE_pipeline_report.md)**: 各ステージの詳細レポート。
* **[③_視聴者インサイト分析.md](③_視聴者インサイト分析.md)**: 参考動画の視聴者コメントから抽出した心理クラスター。
* **[④_動画の逆解析.md](④_動画の逆解析.md)**: 動画全体の論理構成や離脱防止ギミックなどの逆解析レポート。
* **[comments_raw.md](comments_raw.md)**: YouTube APIから抽出した生コメントのMarkdownデータ。
* **[fetch_comments.sh](fetch_comments.sh)**: コメント取得に使用したシェルスクリプト。
