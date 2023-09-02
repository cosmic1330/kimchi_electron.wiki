electron-update不支援"私有庫"請公開，或使用generic
```json
"publish": [
      {
        "provider": "generic",
        "url": "http://127.0.0.1:8000/api/apps/My First App"
      }
    ],
```

case1app: v0.0.0
gitjub release:v0.0.1
electron-update result:更新不會被觸發

case1app: v0.0.0
gitjub release:v0.1.0
electron-update result:更新會被觸發