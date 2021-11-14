# ec2 인스턴스를 만듭니다. 
1. os : ubuntu 20
1. instance type : micro 
1. security group : 22, 80 port 개방
1. key-pair를 생성하고 다운로드 받습니다.

# ec2 인스턴스에 접속합니다.
1. ssh -i KEY_PAIR_NAME.pem ubuntu@PUBLIC_IP_ADDRESS

# 인스턴스를 복제합니다.
1. git clone https://github.com/web-n/node.js-mysql.git
1. cd node.js-mysql

