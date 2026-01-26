
#start
cd/nginx
start  nginx

#stop
nginx -s stop   , ps use .\nginx -s stop

#restart
nginx -s reload  


4. การแก้ไขไฟล์คอนฟิก
ไฟล์หลักคือ nginx.conf อยู่ในโฟลเดอร์ conf
สามารถแก้ไขเพื่อกำหนด port, root directory, หรือเพิ่ม reverse proxy

ไปที่โฟลเดอร์ที่ติดตั้ง Nginx เช่น C:\nginx\conf
เปิดไฟล์ nginx.conf ด้วย Notepad หรือ VS Code
มองหาบรรทัดที่อยู่ใน block server { ... } เช่น:


server {
    listen       80;
    server_name  localhost;

    location / {
        root   html;
        index  index.html index.htm;
    }
}
เปลี่ยนค่า listen 80; เป็น:
nginx
listen 8090;

บันทึกไฟล์
รีโหลด Nginx ด้วยคำสั่ง:
Code
nginx -s reload


-- php for nginx
• run php
cd C:\xampp\php
php-cgi.exe -b 127.0.0.1:9000

-- config nginx
2. แก้ไขไฟล์ nginx.conf
เปิดไฟล์ conf\nginx.conf แล้วเพิ่มการตั้งค่าใน server { ... } เช่น:
server {
    listen       8090;
    server_name  localhost;

    root   html;
    index  index.php index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }

    # รองรับ PHP
    location ~ \.php$ {
        fastcgi_pass   127.0.0.1:9000;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }

}









