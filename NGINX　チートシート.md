
### 静的ファイルをブラウザ側でキャッシュさせる

```nginx
  server {
    location ~ .*\.(htm|html|css|js|jpg|png|gif|ico) {
      expires 24h;
      add_header Cache-Control public;
    }
```


### botからのリクエストをUserAgentで弾くとき (isucon10参照)

```nginx
map $http_user_agent $bot {
  default 0;
  "~ISUCONbot" 1;
  "~Mediapartners-ISUCON" 1;
  "~ISUCONCoffee" 1;
  "~ISUCONFeedSeeker" 1;
  "~crawler \(https://isucon\.invalid/(support/faq/|help/jp/)" 1;
  "~isubot" 1;
  "~Isupider" 1;
  "~*(bot|crawler|spider)(?:[-_ .\/;@()]|$)" 1;
}

server {
    root /home/isucon/isucon10-qualify/webapp/public;
    listen 80 default_server;
    listen [::]:80 default_server;

    if ($bot = 1) {
        return 503;
    }
}
```