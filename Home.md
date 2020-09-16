## アプリケーション全体
1. ディレクトリ構成

2. 構成の説明
 - 今回は要求仕様から考え、モノリポジトリ構成のマイクロサービスアーキテクチャとしました。
 - マイクロサービスはsrc配下に実装し、気象情報取得用サービスと表示用サービスをそれぞれ、fetcherとservicerとして作成しています。
 - Dockerfileはdockerディレクトリに切り出し、ローカル環境開発用のdockerfileはサービスごとにdev配下に、本番用dockerfileはprd配下に配置しています。
 - kubernetesの設定ファイルはk8s配下に、サービスごとにディレクトリを切ってそれぞれ配置しています。
 - 各マイクロサービスの詳細とディレクトリ構成については別途github側に記載しています。
 - マイクロサービス間の依存をなくすため、フレームワークや設定ファイルの共有は行なっていません。


## インフラ
1. 利用したクラウドサービス
GKE
採用理由：会社で使っており、馴染んでいたため。今回の要求仕様上、AWSとGKEのどちらでも実現可能なアプリケーションだと判断したため、学習コストの観点から決定しました

2. インフラ構成
マシンタイプ: n1-standard-2を利用
cluster: cluster autoscalingを使用し、podがauto scaleによるリソースの増減に合わせて、自動でnodeの数を調整しています。
pod構成：
 otenki-fetcher:
 - タイプ：CronJob
 - 概要：1時間に1回、気象情報をAPIで取得するバッチを実行する。
 - 実行後毎回破棄され、処理量も多くないためauto-scalingの対象外としています。
 otenki-servicer:
 - タイプ：Deployment, service, Horizontal Pod Autoscaling
 - 概要：気象情報のダウンロードを行うためのフロント側のアプリケーション
 - 内部のヘルスチェック用APIをlivenessprobeで実行し、定期的に死活監視を行なっています。
 - nginxによるloadbalancingとはserviceで通信を行なっています。
 - HPAでは最低1つ、最大3つのpodを負荷に応じて増減させます。（数については負荷試験まで行えなかったため、決めで行なっております）
 otenki-postgres:
 - タイプ：Deployment,service
 - 概要：postgresの実行
 - persistent volumeを利用して、データの永続化を行なっています。
 - 他podからの通信を受けるため、serviceを作成しています。
 otenki-nginx:
 - タイプ：Deployment,service,ingress
 - 概要：nginxによるロードバランシングを行います
 - HPAでは最低1つ、最大3つのpodを負荷に応じて増減させます。（数については負荷試験まで行えなかったため、決めで行なっております）
 - ingressにより、クラスター外からのアクセスを許可しています。
 - nginx.confの設定で、otenki-servicerへリクエストをフォワードします。
 otenki-migartion:
 - タイプ：Job
 - 概要：DBへのマイグレーション用に準備したJobです

問題点：
 1. 継続的CI/CDをサポートしていない
 - 本来であればCloud buildやspinnakerを利用し、継続的なCI/CDを実現すべきですが、今回は時間が足りずできませんでした。
 そのため、imageのbuild→GKEへのデプロイは全て手動で行う必要があり、迅速なアプリケーションの更新と更新状況の監視ができません。
 2. 宣言的なインフラ構築をサポートしていない
 - 保守性の観点から、terraformなどを利用したIaaCによる宣言的な構築を行うべきですが、今回は時間が足りずできませんでした。
 そのため、GKEの構築を手動で行う必要があり、また設定変更のバージョン管理ができません。
 3. 同一リポジトリにアプリケーションとインフラが共存している
 - 個人的には職務領域の関心に合わせてリポジトリを切り分ける方が、開発のし易さに寄与すると思います。
 今回は課題の提出のし易さ、要求仕様の規模を鑑みて同一リポジトリ配下に実装しましたが、拡張を見越すのであればインフラとアプリケーションは切り分けて管理すべきかと思います。

## アプリケーション
言語： golang v1.14
ディレクトリ構成：
設計：
 - 依存解決はgo moduleを使用
 - webフレームワークのechoインスタンスやdbインスタンス、configインスタンスをインクルードした独自のOtenkiフレームワークを簡易的なフレームワークとして作成し、使用しています。
 - ormはgormを使用しています
 - app配下にビジネスロジックを配置し、apiではリクエストの処理、entityではDBへのCRUDを行なっています。




ローカル環境の構築とアプリケーションの実行手順：
0.
golang
docker
git
をinstallしてください

1. このリポジトリをローカルにクローンします
2. otenkiディレクトリへ移動
3. docker-compose pull
4. docker-compose up --build
以降の作業は別の窓を立ち上げて行なってください
6. migrationの実行（スキーマ定義とseedのマイグレーション）
 1. docker-compose exec migration /bin/sh
 2. goose up
 3. 完了したらexitでコンテナから出ても大丈夫です。
7. fetcher-appの起動
 1. docker-compose exec fetcher-app /bin/sh
 2. fresh -c fresh.conf（ホットリロード環境が立ち上がります）
 3. localhost:8000へアクセス
8. servicer-appの起動
 1. docker-compose exec servicer-app /bin/sh
 2. fresh -c fresh.conf（ホットリロード環境が立ち上がります）
 3. localhost:8001へアクセス
9. バッチの手動実行
 1. localhost:8000/batch/hourly_weather_info をブラウザで叩くと直近1時間の天気が取得できます。
10. 気象情報の取得
 1. localhost:8000/batch/hourly_weather_info?from=&to=をブラウザで叩くと、unixtimeでfromからtoまでの時間の気象情報がCSV形式で吐き出されます。