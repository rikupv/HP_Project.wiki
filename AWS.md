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
### ドメインの取得
<img src="https://user-images.githubusercontent.com/64123382/171178462-f206b19d-2d92-4266-8cae-5b8e87fc9304.png" width="500px">
<img src="https://user-images.githubusercontent.com/64123382/171178768-e4566541-d50c-4e4f-b1c5-3cf2923b5aba.png" width="500px">

### ACM
<img src="https://user-images.githubusercontent.com/64123382/171179227-dec2d174-bdcf-4da8-af3c-44066979b08b.png" width="800px">
<img src="https://user-images.githubusercontent.com/64123382/171180352-a4346a7d-5f11-4b3c-8782-5349c5a040e9.png" width="500px">



<img src="https://user-images.githubusercontent.com/64123382/171181115-0ff3eb19-91b7-40fc-b6e9-638392059535.png" width="500px">




### EC2の立ち上げ
こちらを参照
https://aws.amazon.com/jp/ec2/getting-started/

### EC2とELB(ALB)の連携
