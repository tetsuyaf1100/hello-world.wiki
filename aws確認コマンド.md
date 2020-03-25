##### Elastic IP一覧の取得
sample
```
ParentNode[?<値1><演算子><値2>]

aws ec2 describe-addresses --output table \
--query 'Addresses[].[PublicIp,InstanceId,PrivateIpAddress]'

aws ec2 describe-addresses --output table \
> --query 'Addresses[?InstanceId==`null`].[PublicIp,InstanceId,PrivateIpAddress]'

aws ec2 describe-instances --output table --query 'sort_by(Reservations[].Instances[].{InstanceId:InstanceId,Tags:Tags[?Key==`Name`].Value|[0],InstanceType:InstanceType,State:State.Name,Ip:PrivateIpAddress,AZ:Placement.AvailabilityZone,Platform:Platform},&Tags)' | head -5



```