LinuxのEC2インスタンスの取得

```
aws ec2 describe-instances --profile=d2-ml --region=ap-northeast-1 --output=table --query 'Reservations[].Instances[?Platform!=`windows`][].{InstanceType: InstanceType, PrivateIp: join(`, `, NetworkInterfaces[].PrivateIpAddress), GlobalIP: join(`, `, NetworkInterfaces[].Association.PublicIp), State: State.Name ,
Name: Tags[?Key==`Name`].Value|[0]}'
```