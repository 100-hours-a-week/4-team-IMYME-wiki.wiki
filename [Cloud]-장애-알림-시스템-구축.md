# 1. 장애대응 필요성

장애가 일어난 시점에 빠르게 대응해서 서비스 손실과 이어지는 사용자 이탈률을 줄이는데 목적으로 한다.

# 2. 장애 상황 선정

## 2.1 시스템의 정상적인 사용이 어려운 경우

- 서비스가 불능이고 이것은 리소스 낭비로 이어지므로 즉각적인 대응이 필요하다고 판단하여 장애 알림 대상으로 선정

# 3. 각 상황별 장애 판단 방법

## 3.1 시스템의 정상적인 사용이 어려운 경우

1. 각 서비스가 완전히 다운되는 경우

   - 헬스체크를 시도하여 생존 여부 판단
   - 헬스체크 실패시 서비스 완전 다운 알람 클라우드 및 해당 담당 개발자들에게 전송

2. 서비스 응답이 자꾸 실패하는 경우 (5xx error 기준)

   - 5분간 100명의 동시요청중 5~9명까지는 응답이 실패해도 재요청으로 처리하고 장애 경고 알람만 보내는 것으로 결정
   - 10% 이상부터는 문제상황이라고 인지하고 장애 확정 알림을 보내 해당 서비스 개발자들 및 엔지니어가 즉시 조치 혹은 롤백 예정

   | 알림 유형      | 오류율   | 근거                                                                                                                                 | 추적                                                                                                         |
   | -------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
   | 장애 경고 알림 | 5~9%     | MVP1에서 100명의 동시요청중 5~9명까지는 응답이 실패해도 해당 사용자 환경에 문제가 있다고 판단, 나머지 90명이 잘 활동하는것이 그 증거 | 추후 해당 수치를 유지한채로 서버를 운영하였을 때, 사용자 이탈률을 추적해 다음 MVP 때 오류율 검토에 반영 예정 |
   | 장애 확정 알림 | 10% 이상 | 사용자 체감 불편 발생 가능, 재요청으로 해결되지 않는 비율                                                                            | 추후 해당 수치 장애                                                                                          |

# 4. 장애 알람

## 4.1 헬스체크 실패 알람

인스턴스 자체의 헬스체크

- 1분간격 헬스체크 1번 실패시 아래의 같은 디스코드 봇이 알람을 보내게 설정, 자세한 구현 방식은 바로 아래 4.2 참고

<img width="900" height="200" alt="image" src="https://github.com/user-attachments/assets/84662091-39e7-4b80-bc8e-c86d06b33556" />

## 4.2 서비스 응답 5xx 10% 이상 알람

5분간격으로 모아진 에러들의 10%가 5xx일 경우 아래 사진과 같이 디스코드 알림

<img width="1106" height="218" alt="image" src="https://github.com/user-attachments/assets/e42e6bee-3c0c-416e-ba26-14ef989484dd" />

### 4.2.1 EC2 IAM Role 설정

- EC2 인스턴스에 `CloudWatchAgentServerPolicy` 정책이 포함된 IAM Role 삽입

### 4.2.2 Nginx 로그 분리

- 각 애플리케이션(Frontend / Backend / AI) 별로 Nginx 접근 로그를 분리하여 수집함으로써,
  장애 발생 시 어떤 서비스 계층에서 문제가 발생했는지 빠르게 식별할 수 있도록 구성했다.

#### 1. nginx sites-available/default 수정

- 각 애플리케이션별 요청이 서로 다른 로그 파일에 기록되도록 설정

```jsx
...

    # 프론트 서버(Next.js 서버)
    location ^~ /api/ {
        access_log /var/log/nginx/fe_access.log json_log;
        error_log /var/log/nginx/fe_error.log;

        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        ...
    }

    # 백엔드 API (Spring Boot)
    location ^~ /server/  {
        access_log /var/log/nginx/be_access.log json_log;
        error_log /var/log/nginx/be_error.log;

        proxy_pass http://127.0.0.1:8080/;
    }

    # AI 서버 (FastAPI)
    location /ai/ {
        access_log /var/log/nginx/ai_access.log json_log;
        error_log /var/log/nginx/ai_error.log;

        proxy_pass http://127.0.0.1:8000/;
    }

    # 프론트 (Next.js SSR)
    location / {
        access_log /var/log/nginx/fe_access.log json_log;
        error_log /var/log/nginx/fe_error.log;

        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        ...
    }
...
```

  <details>
  <summary> 전체 nginx sites-available/default 코드 </summary>
  
  ```
  # /etc/nginx/sites-available/default
  
  # 80 -> 443 리다이렉트
  server {
      listen 80;
      listen [::]:80;
  
      server_name imymemine.kr www.imymemine.kr;
  
      location ^~ /.well-known/acme-challenge/ {
          root /var/www/certbot;
      }
  
      location = /robots.txt {
          root /var/www/html;
          access_log off;
          log_not_found off;
      }
  
      location / {
          return 301 https://$host$request_uri;
      }
  }
  
  # HTTPS reverse proxy
  server {
      listen 443 ssl;
      listen [::]:443 ssl;
  
      server_name imymemine.kr www.imymemine.kr;
  
      ssl_certificate     /etc/letsencrypt/live/imymemine.kr/fullchain.pem;
      ssl_certificate_key /etc/letsencrypt/live/imymemine.kr/privkey.pem;
  
      include /etc/letsencrypt/options-ssl-nginx.conf;
      ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
  
      location = /robots.txt {
          root /var/www/html;
          access_log off;
          log_not_found off;
      }
  
      # 공통 프록시 헤더
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
  
      # Next가 외부 origin 추론할 때 도움되는 헤더
      proxy_set_header X-Forwarded-Host $host;
      proxy_set_header X-Forwarded-Port $server_port;
  
      # 프론트 서버(Next.js 서버)
      location ^~ /api/ {
          access_log /var/log/nginx/fe_access.log json_log;
          error_log /var/log/nginx/fe_error.log;
          proxy_pass http://127.0.0.1:3000;
          proxy_http_version 1.1;
  
          proxy_set_header Host $host;
          proxy_set_header X-Forwarded-Host $host;
          proxy_set_header X-Forwarded-Proto $scheme;
          proxy_set_header X-Forwarded-Port $server_port;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  
          proxy_redirect http://localhost:3000 https://$host;
          proxy_redirect http://127.0.0.1:3000 https://$host;
      }
  
      # 백엔드 API (Spring Boot)
      location ^~ /server/  {
          access_log /var/log/nginx/be_access.log json_log;
          error_log /var/log/nginx/be_error.log;
          proxy_pass http://127.0.0.1:8080/;
      }
  
      # AI 서버 (FastAPI)
      location /ai/ {
          access_log /var/log/nginx/ai_access.log json_log;
          error_log /var/log/nginx/ai_error.log;
          proxy_pass http://127.0.0.1:8000/;
      }
  
      # 프론트 (Next.js SSR)
      location / {
          access_log /var/log/nginx/fe_access.log json_log;
          error_log /var/log/nginx/fe_error.log;
          proxy_pass http://127.0.0.1:3000;
          proxy_http_version 1.1;
  
          proxy_set_header Host $host;
          proxy_set_header X-Forwarded-Host $host;
          proxy_set_header X-Forwarded-Proto $scheme;
          proxy_set_header X-Forwarded-Port $server_port;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  
          proxy_redirect http://localhost:3000/ /;
          proxy_redirect https://localhost:3000/ /;
          proxy_redirect http://127.0.0.1:3000/ /;
          proxy_redirect https://127.0.0.1:3000/ /;
      }
  }
  
  ```
  </details>
  
#### 2. nginx.conf에 CloudWatch용 JSON 포맷 추가

```
...

#  CloudWatch용 JSON 포맷 추가
log_format json_log escape=json '{'
        '"time":"$time_iso8601",'
        '"remote_addr":"$remote_addr",'
        '"status":$status,'
        '"request":"$request",'
        '"request_time":$request_time,'
        '"upstream_response_time":"$upstream_response_time",'
        '"body_bytes_sent":$body_bytes_sent'
    '}';
...
```

<details>
<summary> 전체 nginx.conf 코드 </summary>

```jsx
user www-data;
worker_processes auto;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log;
include /etc/nginx/modules-enabled/*.conf;

events {
        worker_connections 768;
        # multi_accept on;
}

http {

        map $http_upgrade $connection_upgrade {
            default upgrade;
            ''      close;
        }
        ##
        # Basic Settings
        ##

        sendfile on;
        tcp_nopush on;
        types_hash_max_size 2048;
        # server_tokens off;

        # server_names_hash_bucket_size 64;
        # server_name_in_redirect off;

        include /etc/nginx/mime.types;
        default_type application/octet-stream;

        ##
        # SSL Settings
        ##

        ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
        ssl_prefer_server_ciphers on;

        ##
        # Logging Settings
        ##
        log_format main
                '$remote_addr - $remote_user [$time_local] '
                '"$request" $status $body_bytes_sent '
                '"$http_user_agent" '
                'request_time=$request_time '
                'upstream_time=$upstream_response_time';

        # ✅ CloudWatch용 JSON 포맷 추가
        log_format json_log escape=json '{'
                '"time":"$time_iso8601",'
                '"remote_addr":"$remote_addr",'
                '"status":$status,'
                '"request":"$request",'
                '"request_time":$request_time,'
                '"upstream_response_time":"$upstream_response_time",'
                '"body_bytes_sent":$body_bytes_sent'
        '}';

        access_log /var/log/nginx/access.log main;

        ##
        # Gzip Settings
        ##

        gzip on;

        ##
        # Virtual Host Configs
        ##

        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/*;
}
```

</details>

### 4.2.3 CloudWatch EC2에 설치

```bash
rm amazon-cloudwatch-agent.deb*
wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/arm64/latest/amazon-cloudwatch-agent.deb
sudo dpkg -i amazon-cloudwatch-agent.deb
```

### 4.2.4 CloudWatch Agent config 구성

`/opt/aws/amazon-cloudwatch-agent/etc/config.json`

```jsx
{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/nginx/fe_access.log",
            "log_group_name": "/nginx/fe",
            "log_stream_name": "{instance_id}"
          },
          {
            "file_path": "/var/log/nginx/be_access.log",
            "log_group_name": "/nginx/be",
            "log_stream_name": "{instance_id}"
          },
          {
            "file_path": "/var/log/nginx/ai_access.log",
            "log_group_name": "/nginx/ai",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}

```

### 4.2.5 CloudWatch Log Group 확인

- 아래 사진은 CloudWatch Logs에 수집된 Nginx 접근 로그를 확인한 것이다.
- 각 로그는 JSON 형식으로 저장되며, 요청 시간, 클라이언트 IP, 요청 API, HTTP 상태 코드, 응답 시간 등의 정보를 포함한다.
- 이 데이터는 이후 CloudWatch 지표 필터를 통해 5xx 에러율을 계산하는 데 사용되며, 장애 감지의 핵심 데이터 소스로 활용된다.
  <img width="700" height="100" alt="image" src="https://github.com/user-attachments/assets/a66f2332-781a-465a-a547-3e04de456364" />
  <img width="1502" height="600" alt="image" src="https://github.com/user-attachments/assets/464ef298-71c3-440a-bf1b-93febfb385f5" />

### 4.2.6 지표 필터 등록

- CloudWatch Logs에 수집된 Nginx 로그를 기반으로 Backend 서버의 전체 요청 수와 5xx 에러 수를 각각 지표로 변환하였다.
- 이를 통해 에러율(5xx 비율) 을 수치로 계산할 수 있게 된다.
  <img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/c65cbbd8-3806-4d34-99f2-2a071e9ed245" />

- BE-5XX-Filter : 500이상 에러들 필터링하는 지표 필터
- BE-Total-Filter : 모든 에러를 필터링하는 지표 필터
- 5xx 에러 필터 패턴 예시<br><br>
  <img width="300" height="650" alt="image" src="https://github.com/user-attachments/assets/071e9687-cb6b-42b9-b650-ebda2acc33cb" />

### 4.2.7 경보 추가

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/aaf27f81-0718-4899-921d-1f1cb1fc27c1" />

위의 두개의 필터 BE-5XX-Filter 및 BE-Total-Filter로 걸러진 필터들의 총 합계 비율을 퍼센트로 환산하였을 때, 10%가 넘으면 작동하는 경보 추가

### 4.2.8 Lambda를 이용한 디스코드 알림 연동

CloudWatch 경보는 SNS 토픽으로 메시지를 발행하고, 해당 SNS를 트리거로 Lambda 함수가 실행되도록 구성했다.

#### 1. 디스코드 훅 연동

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/4bd54e7b-ec9b-41ef-be28-e0d8f10c5e63" />

#### 2. lambda_function.py 작성

```python
import json
import urllib.request

DISCORD_WEBHOOK_URL = [디스코드 훅 링크]

LOG_LINKS = {
    "BE": "https://ap-northeast-2.console.aws.amazon.com/cloudwatch/home?region=ap-northeast-2#logsV2:log-groups/log-group/$252Fnginx$252Fbe",
    "FE": "https://ap-northeast-2.console.aws.amazon.com/cloudwatch/home?region=ap-northeast-2#logsV2:log-groups/log-group/$252Fnginx$252Ffe",
    "AI": "https://ap-northeast-2.console.aws.amazon.com/cloudwatch/home?region=ap-northeast-2#logsV2:log-groups/log-group/$252Fnginx$252Fai"
}

def lambda_handler(event, context):
    sns_message = event['Records'][0]['Sns']['Message']

    try:
        alarm = json.loads(sns_message)
        alarm_name = alarm.get('AlarmName', 'Unknown')
        new_state = alarm.get('NewStateValue', 'Unknown')
        reason = alarm.get('NewStateReason', '')

        if new_state == 'ALARM':
            emoji = '🚨'
            color_text = 'ALERT'
        elif new_state == 'OK':
            emoji = '✅'
            color_text = 'OK'
        else:
            emoji = '⚠️'
            color_text = new_state

        error_rate = ''
        if 'datapoints' in reason:
            start = reason.find('[') + 1
            end = reason.find(' (')
            if start > 0 and end > 0:
                error_rate = reason[start:end]

        server_type = 'BE'
        if 'FE' in alarm_name:
            server_type = 'FE'
        elif 'AI' in alarm_name:
            server_type = 'AI'

        log_link = LOG_LINKS.get(server_type, LOG_LINKS['BE'])

        content = emoji + " **[" + color_text + "] " + alarm_name + "**\n"
        if error_rate:
            content += "Error Rate: **" + str(round(float(error_rate), 1)) + "%**\n"
        content += "Log: " + log_link

    except:
        content = "Alert: " + sns_message[:500]

    discord_message = {"content": content}

    req = urllib.request.Request(
        DISCORD_WEBHOOK_URL,
        data=json.dumps(discord_message).encode('utf-8'),
        headers={
            'Content-Type': 'application/json',
            'User-Agent': 'AWS-Lambda-SNS-Discord'
        },
        method='POST'
    )

    urllib.request.urlopen(req)

    return {'statusCode': 200}
```

#### 3. 트리거 연동

<img width="650" height="300" alt="image" src="https://github.com/user-attachments/assets/7f3f5686-13d6-4cd7-bf64-1994754ced3a" />

<img width="700" height="330" alt="image" src="https://github.com/user-attachments/assets/3002c5fb-1188-40e4-8bbf-042a33a8d99e" />

### 4.2.9 알람 확인

1. 500에러 발생<br><br>
   <img width="550" height="500" alt="image" src="https://github.com/user-attachments/assets/46467e7b-bfd8-458a-a3b6-8f0124e5f225" />

2. 디스코드 알람<br><br>
   <img width="400" height="100" alt="image" src="https://github.com/user-attachments/assets/1f96b996-cbe2-48be-9de1-ed0cce4b4652" />

# 5. 장애 대응 방법

1. 디스코드 알람에서 로그를 확인한 후 로그 링크를 클릭<br><br>
   <img width="400" height="100" alt="image" src="https://github.com/user-attachments/assets/8bfbde27-8cb4-4ab1-b343-5453931f430c" />

2. 로그스트림 클릭<br><br>
   <img width="400" height="100" alt="image" src="https://github.com/user-attachments/assets/8b228c6b-89b2-481a-89a7-ad6222927d2f" />

3. 로그이벤트 검색<br><br>
   <img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/4ca5f53f-fb74-44c6-a834-5feb9a237989" />

- 검색 창에 입력
  ```bash
  { $.status >= 500 }
  ```
  해당 페이지에서 어떤 API가 어느시간대에 500에러가 발생했는지 확인할 수 있다.

4. 3번에서 얻은 에러 api와 시간 정보를 가지고 백엔드 서버 로그에서 500에러 발생한 api 및 확인

# 6. 개선 필요 사항

- 5번 프로세스가 개발자 입장에서는 너무 복잡하다.
- 현재 EC2로그에 들어가서 500발생 시간대와 API를 가지고 로그 검색을 하기에는 로그가 너무 많아 어려운 상황이기 때문에 로그 분석 환경을 별도로 만들어 개발자들에게 제공할 필요성이 있다.
