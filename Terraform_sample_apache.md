bash
```
export TF_VAR_public_key=`cat ~/auth.pub`
```

main.tf
```
resource "aws_security_group" "example_ec2"{
  name = "example_ec2"

  ingress{
    from_port = 80
    to_port = 80
    protocol = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # SSH access from anywhere
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress{
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

variable "public_key" {}
resource "aws_key_pair" "auth" {
  key_name = "auth"
  public_key = "${var.public_key}"
}


resource "aws_instance" "example" {
  ami = "ami-0c3fd0f5d33134a76"
  instance_type = "t3.micro"
  vpc_security_group_ids = [aws_security_group.example_ec2.id]
  key_name = "${aws_key_pair.auth.id}"

  user_data = <<EOF
  #!/bin/bash
  yum install -y httpd
  systemctl start httpd.service
EOF

  tags = {
    Name = "example"
  }
}

output "example_public_dns"{
  value = aws_instance.example.public_dns
}

```