讀者可以搭配書籍 + 原本的預設 Nginx 設定看看，此處僅加上基本設置

```
http {
    # 其餘暫時省略
    server_tokens off; # 記得加上這個關掉版本號
server { 
    listen 80; # 監聽 80 埠，暫時使用 HTTP 
    # 提供靜態文件 
    location / { 
        root /opt/homebrew/var/www; ＃自行定義要放入靜態檔案的位置 
        index index.html; # 默認返回index.html作為入口文件
        try_files $uri /index.html; # 支持前端路由 (SPA)，未匹配的路徑返回 index.html
    } 
    # 代理API請求到後端服務 
    location /api/ { 
        proxy_pass http://localhost:4000; # 將 /api 請求代理到後端服務 
        proxy_set_header Host $host; # 傳遞原始主機名 
        proxy_set_header X-Real-IP $remote_addr; # 傳遞使用者的真實IP地址
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; # 記錄整個代理鏈中的IP 
        proxy_set_header X-Forwarded-Proto $scheme; # 傳遞協議（http 或 https）
    } 
}
}
```