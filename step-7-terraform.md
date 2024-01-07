# terraform
在學會直接登入aws使用網頁架設伺服器後  
接著嘗試使用此工具進行架設以及配置  
其可以用於許多線上服務平台(包含AWS)  
並且功能強大

# 優點  
使用此工具最大的優點
就是能使伺服器的架設過程簡化  
直接使用其專屬的伺服器配置檔案進行設定  
不需要透過網頁UI分開操作  
  
專案式配置也使得伺服器部署變得更加容易  
在配置檔案設定完成後  
僅需要1行指令便可以套用又或是解除部署  

# 缺點
由於少了UI  
很多連結相關的設定以及ID的調用都不會自己補齊  
而且對於aws中各項功能在配置檔案中都有許多不同功能的定義  
學習成本較高不易上手  
也因為如此  
若是對於aws等雲端服務的架構不熟的話  
是很難使用此工具進行伺服器架設的作業  
會需要很熟悉架構故入門門檻高  

# terraform期末作業
使用terraform進行配置  
建立一含有ALB, 2 subnet, 2 ec2的伺服器  
程式碼如下  

我覺得比起無ALB伺服器架設下  
由於多了ALB  
故要多設定SG, TG等等  
而且還多了許多需要綁定的操作  
以及如ALB設定等等的操作  
讓原本應該簡單的小伺服器範本  
在不熟悉terraform關鍵字等的前提下  
變得難上許多  
要花費很多時間查詢指令參數等  
但是同時在完成後  
也馬上就意識到這個工具的強大  
因為在繁瑣的設定後  
進行部屬以及維護的難度大大的降低  
如果再多花一些時間研究  
對我而言會是一個非常有力的工具
```tf
provider "aws" {
  region = "us-east-1"
}

# 建立VPC
resource "aws_vpc" "hwvpc"{
    cidr_block="192.168.0.0/16"
    tags = {
        Name = "hwvpc"
    }
}

# 建立subnet-a
resource "aws_subnet" "hwvpc-web-a" {
    vpc_id = "${aws_vpc.hwvpc.id}"
    cidr_block = "192.168.1.0/24"
    availability_zone = "us-east-1a"
    tags = {
        Name = "hwvpc-web-a"
    }
}

#建立subnet-b
resource "aws_subnet" "hwvpc-web-b" {
    vpc_id = "${aws_vpc.hwvpc.id}"
    cidr_block = "192.168.2.0/24"
    availability_zone = "us-east-1b"
    tags = {
        Name = "hwvpc-web-a"
    }
}

# 建立igw
resource "aws_internet_gateway" "hwvpc-igw" {
    vpc_id="${aws_vpc.hwvpc.id}"
    tags = {
        Name = "hwvpc-igw"
    }
}

# 建立rt
resource "aws_route_table" "hwvpc-rt" {
    vpc_id="${aws_vpc.hwvpc.id}"

    route {
        cidr_block="0.0.0.0/0"
        gateway_id = "${aws_internet_gateway.hwvpc-igw.id}"
    }

    tags = {
        Name = "hwvpc-rt"
    }
}

# 關聯rt-a
resource "aws_route_table_association" "hwvpc-rt-ass-a" {
    subnet_id = aws_subnet.hwvpc-web-a.id
    route_table_id = aws_route_table.hwvpc-rt.id
}

# 關聯rt-b
resource "aws_route_table_association" "hwvpc-rt-ass-b" {
    subnet_id = aws_subnet.hwvpc-web-b.id
    route_table_id = aws_route_table.hwvpc-rt.id
}

# 建立sg
resource "aws_security_group" "sg_hwvpc" {
    name = "sg_hwvpc"
    description="security group for hwvpc"
    vpc_id="${aws_vpc.hwvpc.id}"

    ingress {
       description = "HTTPS traffic"
       from_port = 443
       to_port = 443
       protocol ="tcp"
       cidr_blocks = ["0.0.0.0/0"]   
    }

    ingress {
       description = "HTTP traffic"
       from_port = 80
       to_port = 80
       protocol ="tcp"
       cidr_blocks = ["0.0.0.0/0"]   
    }

    ingress {
       description = "SSH traffic"
       from_port = 22
       to_port = 22
       protocol ="tcp"
       cidr_blocks = ["0.0.0.0/0"]   
    }

    egress {
        from_port = 0
        to_port = 0
        protocol ="-1"
        cidr_blocks= ["0.0.0.0/0"]  
    }

    tags = {
        Name = "sg_hwvpc"
    }
}

# 建立nic-a
resource "aws_network_interface" "hw-webserver-nic-a" {
    subnet_id = aws_subnet.hwvpc-web-a.id
    private_ips=["192.168.1.100"]
    security_groups = ["${aws_security_group.sg_hwvpc.id}"]  
}

# 建立nic-b
resource "aws_network_interface" "hw-webserver-nic-b" {
    subnet_id = aws_subnet.hwvpc-web-b.id
    private_ips=["192.168.2.100"]
    security_groups = ["${aws_security_group.sg_hwvpc.id}"]  
}

# 建立eip-a
resource "aws_eip" "web-eip-a" {
    vpc = true
    network_interface = aws_network_interface.hw-webserver-nic-a.id
    associate_with_private_ip = "192.168.1.100"
    depends_on = [aws_internet_gateway.hwvpc-igw] 
}

# 建立eip-b
resource "aws_eip" "web-eip-b" {
    vpc = true
    network_interface = aws_network_interface.hw-webserver-nic-b.id
    associate_with_private_ip = "192.168.2.100"
    depends_on = [aws_internet_gateway.hwvpc-igw] 
}

# 建立EC2機器1
resource "aws_instance" "hw-webserver-1" {
  ami="ami-0c7217cdde317cfec"
  instance_type = "t2.micro"
  availability_zone = "us-east-1a"
  key_name = "forawsclass"

  network_interface {
    device_index = 0
    network_interface_id = aws_network_interface.hw-webserver-nic-a.id
  }
  
  user_data = <<-EOF
              #!/bin/bash
              sudo apt update -y
              sudo apt install apache2 -y
              sudo systemctl start apache2
              sudo bash -c 'echo hw web server 1' > /var/www/html/index.html
              EOF   
  tags ={
    Name = "hw-web-server-1"
  }
}

# 建立EC2機器2
resource "aws_instance" "hw-webserver-2" {
  ami="ami-0c7217cdde317cfec"
  instance_type = "t2.micro"
  availability_zone = "us-east-1b"
  key_name = "forawsclass"

  network_interface {
    device_index = 0
    network_interface_id = aws_network_interface.hw-webserver-nic-b.id
  }
  
  user_data = <<-EOF
              #!/bin/bash
              sudo apt update -y
              sudo apt install apache2 -y
              sudo systemctl start apache2
              sudo bash -c 'echo hw web server 2' > /var/www/html/index.html
              EOF   
  tags ={
    Name = "hw-web-server-2"
  }
}

# 建立alb
resource "aws_lb" "hw-webserver-alb" {
  name = "hw-lb"
  internal = false
  load_balancer_type = "application"
  security_groups = ["${aws_security_group.sg_hwvpc.id}"]
  subnets = ["${aws_subnet.hwvpc-web-a.id}","${aws_subnet.hwvpc-web-b.id}"]

  enable_deletion_protection = false

  tags = {
    Environment = "production"
    Name = "hw-webserver-alb"
  }
}

# 建立tg-1
resource "aws_lb_target_group" "hwvpc-tg-1" {
  name = "hwvpc-tg-1"
  port = "80"
  protocol = "HTTP"
  vpc_id = "${aws_vpc.hwvpc.id}"
}

# 建立tg-2
resource "aws_lb_target_group" "hwvpc-tg-2" {
  name = "hwvpc-tg-2"
  port = "80"
  protocol = "HTTP"
  vpc_id = "${aws_vpc.hwvpc.id}"
}

# 綁定機器1到tg1
resource "aws_lb_target_group_attachment" "hwvpc-tg-att-a" {
  target_group_arn = aws_lb_target_group.hwvpc-tg-1.arn
  target_id        = aws_instance.hw-webserver-1.id
  port             = 80
}

# 綁定機器2到tg2
resource "aws_lb_target_group_attachment" "hwvpc-tg-att-b" {
  target_group_arn = aws_lb_target_group.hwvpc-tg-2.arn
  target_id        = aws_instance.hw-webserver-2.id
  port             = 80
}

# 設定alb規則
resource "aws_lb_listener" "hw-webserver-alb-lis" {
  load_balancer_arn = aws_lb.hw-webserver-alb.arn
  port              = "80"
  protocol          = "HTTP"

  default_action {
    type = "forward"

    forward {
      target_group {
        arn = aws_lb_target_group.hwvpc-tg-1.arn
        weight = 1
      }

      target_group {
        arn = aws_lb_target_group.hwvpc-tg-2.arn
        weight = 1
      }
    }
  }
}
```