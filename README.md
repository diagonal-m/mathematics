# mathematics

数値計算・機械学習・データ分析用の Jupyter ノートブック環境です。Docker で JupyterLab を起動します。

## 必要なもの

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/)

## 使い方

### 起動

```bash
docker compose up -d
```

ブラウザで [http://localhost:8888/lab](http://localhost:8888/lab) を開きます。

### 停止

```bash
docker compose down
```

### ログの確認

```bash
docker compose logs -f jupyter
```

## ディレクトリ構成

```
.
├── Dockerfile           # JupyterLab イメージ定義
├── docker-compose.yml   # コンテナ起動設定
├── requirements.txt     # Python パッケージ
└── notebooks/           # ノートブック置き場（ホストと共有）
```

`notebooks/` 配下に `.ipynb` を置くと、コンテナ再起動後もそのまま利用できます。

## 含まれる主なパッケージ

- JupyterLab / Notebook
- NumPy, Pandas, scikit-learn
- Matplotlib, Seaborn, japanize-matplotlib
- LangChain, OpenAI
- BeautifulSoup, requests ほか

追加したいパッケージは `requirements.txt` を編集し、イメージを再ビルドしてください。

```bash
docker compose build --no-cache
docker compose up -d
```

## 注意

ローカル開発向けに Jupyter のトークン・パスワードは無効化しています。外部ネットワークから公開する場合は、`Dockerfile` 内の `jupyter_lab_config.py` で認証を有効にしてください。
