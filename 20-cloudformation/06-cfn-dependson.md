# CloudFormation DependsOn

## Default behavior

- Creates, updates and deletes resources in parallel by default
- Tries to determine the dependency order of resources automatically
- Infers dependency order implicitly from references between resources

## Implicit dependencies

- Example chain: VPC => Subnet => EC2 Instance
- CloudFormation reads the references between these resources to infer their order
- Creates the VPC first, then the Subnet, then the EC2 Instance

```yaml
Resources:
  MyVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16

  MySubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref MyVPC
      CidrBlock: 10.0.1.0/24

  MyInstance:
    Type: AWS::EC2::Instance
    Properties:
      SubnetId: !Ref MySubnet
      InstanceType: t3.micro
      ImageId: ami-1234567890abcdef0
```

## Explicit dependencies with DependsOn

- Explicitly tells CloudFormation the dependency order of resources
- Useful when CloudFormation cannot determine the order implicitly

### Example: EIP and Internet Gateway attachment

```yaml
Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16

  InternetGateway:
    Type: AWS::EC2::InternetGateway

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  PublicInstance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0abcdef1234567890
      InstanceType: t3.micro
      SubnetId: !Ref PublicSubnet

  EIPForInstance:
    Type: AWS::EC2::EIP
    DependsOn: AttachGateway
    Properties:
      Domain: vpc
      InstanceId: !Ref PublicInstance
```

### Why DependsOn is needed here

- An EC2-VPC Elastic IP requires the VPC's Internet Gateway to be attached before the EIP is created
- `EIPForInstance` references `PublicInstance` but not `AttachGateway`
- CloudFormation cannot infer the dependency from resource properties
- Without `DependsOn`, CloudFormation may try to create the EIP too early
- `DependsOn: AttachGateway` makes CloudFormation create `AttachGateway` before `EIPForInstance`
