# AWS基礎知識 
### Amazon EC2(Elastic Compute Cloud)
IaaS型の仮想マシンを提供するサービス。Elasticとは伸縮性が高いという意味であり、コンピュータの能力や台数を拡張/縮小することが可能。
仮想サーバはインスタンスと呼ばれる。(仮想サーバはリソースの統合や分割、複数のOSの管理が可能)

### ELB(Elastic Load Balancing)
受信した通信を指定した複数の宛先(ターゲットグループ)に自動的に分散させる機能(負荷分散機能)もつ。
→処理能力や耐障害性を高め、サービスの影響を最小限抑えすことができる。
* ALB：ALBはL7レイヤー(HTTP/HTTPS)の負荷分散に使用される。ユーザからのアクセスを受け、EC2インスタンスやLambda関数などに負荷分散をするために使用される。
ELBは他にもNLBやCLBなどがある。

* ターゲットグループ：ターゲットはリクエストの振り分け先となる対象のこと。グループ化したものがターゲットグループ。

※今回はALBを使用。料金の関係でEC2は一つ。

### Route53
AWSが提供するDNS。DNSというのはドメイン名からIPアドレスを変換するプロトコル。DNSがなければドメイン名を使用してWebサイトにアクセスできない。(いちいちIPアドレスを覚える必要がある)

* DNSサーバー：役割ごとに大きく分けると二種類存在。一つは権威DNSサーバーでゾーンという単位でドメイン名とIPアドレスを管理する。
もう一つは、フルサービスリゾルバと呼ばれ、自身ではドメイン名とIPアドレスの情は持たず、他のDNSサーバーに問い合わせて名前解決を行う役割を持つサーバー。
　　
* ホストゾーン：権威DNSを持つゾーンのことをホストゾーンと呼ぶ。ホストゾーンはパブリックホストゾーンとプライベートホストゾーンの二種類があり、パブリックに関してはインターネット上に公開され、プライベートはVPC内のドメイン名を管理し、外部には公開されない。

※VPC：AWS上に作成できるプライベート仮想ネットワーク空間。

### ACM
SSL/TLS証明書発行サービス。ACMを使用することによって簡単にSSL/TLSの対応、更新が可能になる。

### SSL
SSL/TLSの違い
https://ssl.sakura.ad.jp/column/ssl_tls/


# 今回のAWS実装流れ
### EC2の立ち上げ
<img src="https://user-images.githubusercontent.com/64123382/171990341-8576902b-7368-4000-8f38-b0c451bd646c.png" width="700px"><br>
EC2を起動するからEC2の立ち上げを行う


<img src="https://user-images.githubusercontent.com/64123382/171990495-469ee10a-5748-4667-a5d4-a6e0d641b310.png" width="700px"><br>
インスタンスを起動の状態にする<br>



※鍵のセキュリティが弱いと入れない可能性があるのでchmodでパーミッションの変更必要

<img src="https://user-images.githubusercontent.com/64123382/171990628-f4e00a89-b45f-4cb1-8efa-866deb327716.png" width="700px"><br>
キーを使用してssh接続でEC2上に接続 ssh -i 鍵 username@hostname
今回はAmazon Linuxを使用したのでユーザ名はec2-user ホスト名はパブリックDNS(アクセスすべきアドレス)<br>

<img src="https://user-images.githubusercontent.com/64123382/171991015-6c0c3573-b6b0-4126-989c-076f1cd18af1.png" width="700px"><br>

今回はこちらをみてapacheをinstall
https://qiita.com/kono-hiroki/items/86af406d95f325b32e4e <br>

<img src="https://user-images.githubusercontent.com/64123382/171992136-484ce778-fc16-40db-ac9a-ed83e3f6cae7.png" width="700px"><br>
接続できたことを確認　セキュリティガバガバなのでインバウンドルールの設定必要
<img src="https://user-images.githubusercontent.com/64123382/171992499-47ad7df6-7e64-455d-87e9-e0b531f810bb.png" width="700px"><br>


### ドメイン登録
<img src="https://user-images.githubusercontent.com/64123382/171993811-9b551815-d610-4393-a094-83ace0d73bec.png" width="700px"><br>
ドメイン登録<br>
<img src="https://user-images.githubusercontent.com/64123382/171994272-cbab8d4a-66fc-4a0b-8340-48a2c05eb9ba.png" width="700px"><br>
登録するとホストゾーンに作成される

### ACMでSSL証明書の発行
<img src="https://user-images.githubusercontent.com/64123382/171179227-dec2d174-bdcf-4da8-af3c-44066979b08b.png" width="800px"><br>
<img src="https://user-images.githubusercontent.com/64123382/171180352-a4346a7d-5f11-4b3c-8782-5349c5a040e9.png" width="500px"><br>
<img src="https://user-images.githubusercontent.com/64123382/171994611-c4561792-4d4c-454f-88ae-75fde0e79a75.png" width="700px"><br>
数分たつと発行済みと表示される<br>

### ELBとEC2の紐づけ
<img src="https://user-images.githubusercontent.com/64123382/171992607-4e8cce6e-4c73-4ae5-a902-f916617f079a.png" width="700px"><br>
三種類あるALBを選択

<img src="https://user-images.githubusercontent.com/64123382/171992715-99c9d065-d698-4f3c-ae9d-d94910080e90.png" width="700px"><br>
使用しているEC2を選択<br>
EC2のサブネットIDをみる。サブネットとVPCの違いは下記↓<br>
https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/VPC_Subnets.html


<img src="https://user-images.githubusercontent.com/64123382/171999921-c5f917c9-c410-46a8-a1a7-642b4bf5ff23.png" width="700px"><br>
ターゲットグループの設定<br>

http1.1とhttp2についてわかりやすく説明↓<br>
https://blog.redbox.ne.jp/http2-cdn.html

<img src="https://user-images.githubusercontent.com/64123382/172000316-eaffb32a-bf6c-4ae6-99bc-448c748e5684.png" width="700px"><br>
インスタンスをターゲットに追加する　ポートはさきほど80で受けとっていたので80を指定する

<img src="https://user-images.githubusercontent.com/64123382/172000076-822f6f1b-0487-459e-be81-0550d90569f6.png" width="700px"><br>
ELBの設定　ACMや上記で作成したターゲットグループを指定する

<img src="https://user-images.githubusercontent.com/64123382/172008125-1612a96a-b58b-40f2-b8ff-a6c1aa9d4a91.png" width="700px"><br>
ポート番号を8080にすると良い。ALB経由だけでEC2へアクセスできるようになる



<img src="https://user-images.githubusercontent.com/64123382/171181115-0ff3eb19-91b7-40fc-b6e9-638392059535.png" width="500px">

ヘルスチェックで403出たときの対応↓<br>
https://qiita.com/tsukamoto/items/04f04eaff131275a929d<br>


### EC2の立ち上げ
こちらを参照
https://aws.amazon.com/jp/ec2/getting-started/

### EC2とELB(ALB)の連携
