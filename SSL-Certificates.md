These notes are based on https://github.com/yongzhihuang/PentaCode/blob/master/HTTPSIn10MinutesWithLetsencrypt/Instructions.txt - Thank you Yong.

1. Go To - https://certbot.eff.org/
2.
> sudo apt-get update<br>
> sudo apt-get install software-properties-common<br>
> For Apache:  sudo apt install -y certbot python3-certbot-apache<br>
> For Nginx:  sudo apt install -y certbot python3-certbot-nginx<br>
> For haproxy:  sudo apt install -y certbot python3-certbot-haproxy<br>

3. Auto, works when you have one virtual server on nginx

3. manual, or if you have multiple virtual servers under nginx<br>
> sudo mkdir /usr/share/nginx/ssl/website.com<br>
> sudo letsencrypt certonly -a webroot --webroot-path=/usr/share/nginx/ssl/website.com/ -d website.com

4. Edit nginx config to add ssl entries<br>
  - Add redirect to https in port 80 block<br>
  return 301 https://$host$request_uri;<br>

  - Add a new block for port 443<br>
>   server {<br>
>     server_name website.com;<br>
>     listen 443 ssl;<br>
>     listen [::]:443 ssl;<br>
>     root /usr/share/nginx/website.com;<br>
>     index index.php index.html index.htm;<br><br>
>     ssl_certificate /etc/letsencrypt/live/website.com/fullchain.pem;<br>
>     ssl_certificate_key /etc/letsencrypt/live/website.com/privkey.pem;<br>
>   }

5. sudo nginx -t

6. sudo service nginx restart


Sample NGINX Config:  https://github.com/yongzhihuang/PentaCode/blob/master/HTTPSIn10MinutesWithLetsencrypt/sample-nginx-config

