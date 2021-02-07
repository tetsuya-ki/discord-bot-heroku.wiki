## WSL2(Ubuntu)で`pip install -r requirements.txt`が失敗する

- 下記を実行し、`libffi-dev`をインストールした後、pythonをインストールし直すと解消
```sh
$ sudo apt-get install libffi-dev
```

https://katsuwosashimi.com/archives/371/python-pip-uwsgi-ctypes-not-found/
