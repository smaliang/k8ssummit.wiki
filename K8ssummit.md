Welcome to the k8ssummit wiki!

# 登入Play with Kubernetes

`https://labs.play-with-k8s.com/`

# 下載與部署 buildpack CLI 套件 - pack

`yum install -y wget`

`wget "https://github.com/buildpacks/pack/releases/download/v0.31.0/pack-v0.31.0-linux.tgz"`

`gzip -d pack-v0.31.0-linux.tgz`

`tar -xvf pack-v0.31.0-linux.tar -C /usr/local/bin/ --no-same-owner pack`

`pack version`

# 準備範例程式

`git clone https://github.com/buildpacks/samples`

`cd samples/apps/java-maven`

# 準備範例程式

`git clone https://github.com/buildpacks/samples`

`cd samples/apps/java-maven`

# 查詢 builder 資訊

`pack builder suggest`

# 透過 pack inspect 檢視 builder 容器鏡像

`pack builder inspect paketobuildpacks/builder-jammy-base`

# 透過 pack build 進行容器鏡像封裝

`pack build myapp --builder paketobuildpacks/builder-jammy-base`

# 透過 pack inspect 檢視應用容器鏡像

`pack inspect myapp`

# 功能測試
`docker run --rm -p 8080:8080 myapp &`

`curl http://127.0.0.1:8080`

# Buildpack Rebase 功能測試

`pack rebase myapp`

