[原因]単なるミスｗ
docker-compose-build.yml実行してnode_modulesが完成する前に次の作業を行ったためｗ

その後、コンテナ内でnpm installが終了すれば、コンテナは役目を終えて停止します。
この様子は、VScodeの拡張機能で「Docker Explorer」をインストールして、
左下の「DOCKER CONTAINERS」を見れば分かります。