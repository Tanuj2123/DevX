# DevX Deployment Guide

DevX is a developer networking app where users can create profiles, find developers, send connection requests, chat with accepted connections, and buy premium memberships.

The backend uses Node.js, Express, MongoDB, Redis, Socket.IO, and Razorpay.

## Run Locally

```bash
cd C:\Users\TANUJ\webdev\BackEnd\DevX
npm install
npm run dev
```

The server runs on `http://localhost:6969`.

Create a `.env` file in the backend folder:

```env
JWT_SECRET=your_jwt_secret
MONGO_URI=your_mongodb_uri
REDIS_CLOUD_USERNAME=your_redis_username
REDIS_CLOUD_PASSWORD=your_redis_password
REDIS_CLOUD_HOST=your_redis_host
REDIS_CLOUD_PORT=your_redis_port
EMAIL_USER=your_email
APP_PASSWORD=your_email_app_password
RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_KEY_SECRET=your_razorpay_secret
RAZORPAY_WEBHOOK_SECRET=your_razorpay_webhook_secret
```

Do not commit `.env` or PEM files.

## API Routes

Most routes require authentication through the HTTP-only `token` cookie.

### Authentication

| Method | Route | Description |
|---|---|---|
| `POST` | `/auth/signup` | Create account and send OTP |
| `POST` | `/auth/verifyEmail` | Verify OTP |
| `POST` | `/auth/login` | Login |
| `POST` | `/auth/logout` | Logout |

Signup example:

```json
{
  "name": "Tanuj",
  "email": "tanuj@example.com",
  "password": "StrongPassword@123",
  "age": 21,
  "gender": "male",
  "photoUrl": "https://example.com/photo.jpg"
}
```

### Profile

| Method | Route | Description |
|---|---|---|
| `GET` | `/profile` | Get logged-in profile |
| `GET` | `/profile/getData/:id` | Get another user's name and photo |
| `PATCH` | `/profile` | Update profile |
| `PATCH` | `/profile/updatePassword` | Change password |
| `DELETE` | `/profile` | Delete account |

### Connections

| Method | Route | Description |
|---|---|---|
| `POST` | `/request/send/:status/:toUserId` | Send `interested` or `ignored` |
| `POST` | `/request/review/:status/:requestId` | Send `accepted` or `rejected` |
| `GET` | `/user/requests/pending` | Get pending requests |
| `GET` | `/user/connections` | Get accepted connections |
| `GET` | `/user/feed?page=1&limit=30` | Get developers to connect with |

The feed supports `page` and `limit`. The maximum limit is `30`.

### Payments

| Method | Route | Description |
|---|---|---|
| `POST` | `/payment/createOrder` | Create Razorpay order |
| `POST` | `/payment/webhook` | Receive Razorpay webhook |
| `GET` | `/payment/verify` | Check premium status |

Create an order:

```json
{
  "membershipType": "silver"
}
```

Membership types are `silver` and `gold`.

### Chat

| Method | Route | Description |
|---|---|---|
| `GET` | `/chat/:chatId` | Get or create chat history |



Socket.IO events:

- `joinChat` - Join a chat room
- `sendMessage` - Send a message
- `messageRecieved` - Receive a message
- `messageError` - Chat error

Users can chat only after their connection is accepted.

## Deploy on AWS

### 1. Connect to EC2

Create an Ubuntu EC2 instance and download its PEM key.

```bash
ssh -i "<path-to-your-pem-file>" ubuntu@ec2-16-178-237-218.ap-southeast-2.compute.amazonaws.com
```

Keep the PEM file private. Do not upload it to GitHub.

### 2. Run the backend

```bash
sudo apt update
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs git

git clone <your-repository-url>
cd DevX
npm install
nano .env

sudo npm install -g pm2
pm2 start npm --name devx-api -- start
pm2 save
```

PM2 commands:

```bash
pm2 list
pm2 logs devx-api
pm2 restart devx-api
pm2 stop devx-api
```

### 3. Deploy the frontend

```bash
npm install
npm run build
sudo apt install -y nginx
sudo systemctl start nginx
sudo systemctl enable nginx
sudo cp -r dist/* /var/www/html/
```

Open port `80` in the EC2 security group.

### 4. Configure Nginx

```bash
sudo nano /etc/nginx/sites-available/default
```

Add this location block:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:6969/;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
}
```

Restart Nginx:

```bash
sudo nginx -t
sudo systemctl restart nginx
```

Example API URL:

```text
http://<EC2-IP>/api/auth/login
```

### 5. Add HTTPS

Create a subdomain at DuckDNS and point it to the EC2 public IP. Open ports `80` and `443`, then run:

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d <subdomain>.duckdns.org
```

Your website will be available at:

```text
https://<subdomain>.duckdns.org
```
