Welcome to the venky wiki!
#!/usr/bin/python
from troposphere import Parameter, Ref, Template, Tags, If, Equals, Not, Join, GetAtt, Output
from troposphere.constants import STRING, VPC_ID, COMMA_DELIMITED_LIST, NUMBER
import troposphere.cloudformation as cloudformation
import troposphere.iam as iam
import troposphere.ec2 as ec2
from troposphere.route53 import RecordSetType
import sys
import os
import inspect

template = Template()
template.add_description(
    "CloudFormation template for creating an EMR cluster"
    )

cluster_name = template.add_parameter(Parameter(
  "ClusterName",
  Description="The name of the EMR Cluster",
  Type="String",
  ))

target_vpc = template.add_parameter(Parameter(
  "TargetVpc",
  Description="The VPC to create the application in",
  Type=VPC_ID,
  ))

instance_type = template.add_parameter(Parameter(
  "InstanceType",
  Description="The instance type for the emr cluster",
  Type="String",
  ))

core_instance_count = template.add_parameter(Parameter(
  "CoreInstanceCount",
  Description="The instance type for the emr cluster",
  Type="Number",
  ))

ec2_key_name = template.add_parameter(Parameter(
  "Ec2KeyName",
  Description="Key name to log into instance",
  Type="String",
  ))

release_label = template.add_parameter(Parameter(
  "ReleaseLabel",
  Description="Release of emr to use",
  Type="String",
  ))

subnet_id = template.add_parameter(Parameter(
  "SubnetId",
  Description="Subnet prefix to deploy emr into",
  Type="String",
  ))

s3_bucket_logs = template.add_parameter(Parameter(
  "S3BucketLogs",
  Description="S3 logging location for emr",
  Type="String",
  ))

s3_bucket_logs_arn = template.add_parameter(Parameter(
  "S3BucketLogsArn",
  Description="S3 arn logging location for emr",
  Type="String",
  ))

s3_bucket_stack_arn = template.add_parameter(Parameter(
  "StackRepositoryArn",
  Description="S3 stack location",
  Type="String",
  ))

account_domain = template.add_parameter(Parameter(
  "AccountDomain",
  Description="Domain for emr",
  Type="String",
  ))

sys_level = template.add_parameter(Parameter(
  "SysLevel",
  Description="Sys level for emr",
  Type="String",
  ))

linux_base_sg = template.add_parameter(Parameter(
  "LinuxBaseSg",
  Description="Base Linux security group",
  Type="String",
  ))

bootstrap_actions_file = template.add_parameter(Parameter(
  "BootstrapActionsFile",
  Description="S3 location for emr bootstrap actions",
  Type="String",
  ))

download_server = template.add_parameter(Parameter(
  "DownloadServer",
  Description="Serving hosting files to be downloaded ",
  Type="String",
  ))

ansible_vars_bootstrap= template.add_parameter(Parameter(
  "AnsibleVarsBootstrap",
  Description = "ansible bootstrap vars",
  Type = "String"
))

configurations_file = template.add_parameter(Parameter(
  "ConfigurationsFile",
  Description="S3 location for emr configurations",
  Type="String",
  ))

step_file = template.add_parameter(Parameter(
  "StepsFile",
  Description="S3 location for emr steps",
  Type="String",
  ))

ansible_vars_step= template.add_parameter(Parameter(
  "AnsibleVarsStep",
  Description = "ansible step vars",
  Type = "String"
))

tags_file = template.add_parameter(Parameter(
  "TagsFile",
  Description="S3 location for emr tags",
  Type="String",
  ))

ebs_kms_arn = template.add_parameter(Parameter(
  "EbsKmsArn",
  Description="Arn for emr ebs kms",
  Type="String",
  ))

s3_kms_arn = template.add_parameter(Parameter(
  "S3KmsArn",
  Description="Arn for the s3 kms",
  Type="String",
  ))

kms_s3_cert_key_alias = template.add_parameter(Parameter(
  "KmsS3CertKeyAlias",
  Description="The kms s3 cert key alias",
  Type="String",
  ))

cert_s3_location = template.add_parameter(Parameter(
  "CertS3Location",
  Description="S3 location for cert",
  Type="String",
  ))

emr_applications = template.add_parameter(Parameter(
  "EMRApplications",
  Description="Applications to be installed on emr",
  Type="String",
  ))

stack_repository_path = template.add_parameter(Parameter(
  "StackRepositoryPath",
  Description="Bamboo dynamic path variable for EMR configurations",
  Type="String",
  ))

additional_info = template.add_parameter(Parameter(
  "AdditionalInfo",
  Description="Additional information",
  Type="String",
  ))

emr_workspace_s3_bucket_permission = template.add_parameter(Parameter(
  "EmrWorkspaceS3BucketPermission",
  Description="Permissions for workspace s3 bucket",
  Type="String",
  ))

emr_s3_bucket_permission = template.add_parameter(Parameter(
  "EmrS3BucketPermission",
  Description="Permissions for emr s3 bucket",
  Type="String",
  ))

emr_app_s3_bucket_permission = template.add_parameter(Parameter(
  "EmrAppS3BucketPermission",
  Description="Permissions for App s3 bucket",
  Type="String",
  ))

emr_archive_s3_bucket_permission = template.add_parameter(Parameter(
  "EmrArchiveS3BucketPermission",
  Description="Permissions for archive s3 bucket",
  Type="String",
  ))

route53_hosted_zone = template.add_parameter(Parameter(
  "Route53HostedZone",
  Description="This is the route53 private hosted zone",
  Type="String",
  ))

emr_audit_s3_bucket_permission = template.add_parameter(Parameter(
  "EmrAuditS3BucketPermission",
  Description="Permissions for App s3 bucket",
  Type="String",
  ))

route53_hosted_zone_id = template.add_parameter(Parameter(
  "Route53HostedZoneId",
  Description="This is the route53 private hosted zone",
  Type="String",
  ))

master_ebs_volume_type = template.add_parameter(Parameter(
  "MasterEbsVolumeType",
  Description="MasterEbsVolumeType",
  Type="String",
  ))

master_ebs_volume_size = template.add_parameter(Parameter(
  "MasterEbsVolumeSize",
  Description="MasterEbsVolumeSize",
  Type="String",
  ))

core_ebs_volume_type = template.add_parameter(Parameter(
  "CoreEbsVolumeType",
  Description="CoreEbsVolumeType",
  Type="String",
  ))

core_ebs_volume_size = template.add_parameter(Parameter(
  "CoreEbsVolumeSize",
  Description="CoreEbsVolumeSize",
  Type="String",
  ))


emrmastersg = ec2.SecurityGroup(
    "EMRMasterSG",
    GroupDescription = "Master group for Elastic MapReduce",
    VpcId = Ref(target_vpc),
    SecurityGroupEgress = [
      {
        "IpProtocol": "tcp",
        "FromPort": "80",
        "ToPort": "80",
        "DestinationPrefixListId": "pl-63a5400a",
        }
      ]
    )

template.add_resource(emrmastersg)

emrslavesg = ec2.SecurityGroup(
    "EMRSlaveSG",
    GroupDescription = "Slave group for Elastic MapReduce",
    VpcId = Ref(target_vpc),
    SecurityGroupEgress = [
      {
        "IpProtocol": "tcp",
        "FromPort": "80",
        "ToPort": "80",
        "DestinationPrefixListId": "pl-63a5400a",
        }
      ]
    )

template.add_resource(emrslavesg)

serviceaccessoutboundmaster = ec2.SecurityGroupRule(
    IpProtocol="tcp",
    FromPort="8443",
    ToPort="8443",
    DestinationSecurityGroupId=Ref(emrmastersg)
    )
serviceaccessoutboundslave = ec2.SecurityGroupRule(
    IpProtocol="tcp",
    FromPort="8443",
    ToPort="8443",
    DestinationSecurityGroupId=Ref(emrslavesg)
    )


emrserviceaccesssg = ec2.SecurityGroup(
    "EMRServiceAccessSG",
    DependsOn = [ "EMRMasterSG", "EMRSlaveSG" ],
    GroupDescription = "Service Access Security Group for Elastic MapReduce",
    VpcId = Ref(target_vpc),
    SecurityGroupEgress = [ serviceaccessoutboundmaster, serviceaccessoutboundslave ]
    )

template.add_resource(emrserviceaccesssg)


def CreateSecurityGroupIngress(RuleName, ipprotocolname, fromport, toport, sourceref, groupid):
  if isinstance(sourceref,ec2.SecurityGroup):
    template.add_resource(ec2.SecurityGroupIngress(
      RuleName,
      IpProtocol = ipprotocolname,
      FromPort = fromport,
      ToPort = toport,
      SourceSecurityGroupId = Ref(sourceref),
      GroupId = Ref(groupid),
      ))
  elif isinstance(sourceref,basestring) and sourceref.startswith('sg-'):
    template.add_resource(ec2.SecurityGroupIngress(
      RuleName,
      IpProtocol = ipprotocolname,
      FromPort = fromport,
      ToPort = toport,
      SourceSecurityGroupId = sourceref,
      GroupId = Ref(groupid),
      ))
  else:
    template.add_resource(ec2.SecurityGroupIngress(
      RuleName,
      IpProtocol = ipprotocolname,
      FromPort = fromport,
      ToPort = toport,
      CidrIp = sourceref,
      GroupId = Ref(groupid),
      ))


def CreateSecurityGroupEgress(RuleName, ipprotocolname, fromport, toport, destinationref, groupid):
  if isinstance(destinationref, ec2.SecurityGroup):
    template.add_resource(ec2.SecurityGroupEgress(
      RuleName,
      IpProtocol = ipprotocolname,
      FromPort = fromport,
      ToPort = toport,
      DestinationSecurityGroupId = Ref(destinationref),
      GroupId = Ref(groupid),
      ))
  elif isinstance(destinationref,basestring) and destinationref.startswith('sg-'):
    template.add_resource(ec2.SecurityGroupEgress(
      RuleName,
      IpProtocol = ipprotocolname,
      FromPort = fromport,
      ToPort = toport,
      DestinationSecurityGroupId = destinationref,
      GroupId = Ref(groupid),
      ))
  else:
    template.add_resource(ec2.SecurityGroupEgress(
      RuleName,
      IpProtocol = ipprotocolname,
      FromPort = fromport,
      ToPort = toport,
      CidrIp = destinationref,
      GroupId = Ref(groupid),
      ))


# Add additional Ingress and Egress rule for master sg
CreateSecurityGroupIngress("EMRMasterInboundFromMasterTCPSG","tcp",0,"65535",emrmastersg,emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundFromMasterUDPSG","udp",0,65535,emrmastersg,emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundFromMasterICMPSG","icmp",-1,-1,emrmastersg,emrmastersg)
CreateSecurityGroupIngress("EMRMasterInbounFromSlaveTCPSG","tcp",0,65535,emrslavesg,emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundFromSlaveUDPSG","udp",0,65535,emrslavesg,emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundSlaveICMPSG","icmp",-1,-1,emrslavesg,emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundFromServiceAccessSG","tcp",8443,8443,emrserviceaccesssg,emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundForHUESG","tcp",8888,8888,"10.10.0.0/8",emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundForZeppelinSG","tcp",8890,8890,"10.0.0.0/8",emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundForZeppelinSSLSG","tcp",9443,9443,"10.0.0.0/8",emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundForHadoopSytatusNameNodeSG","tcp",50070,50070,"10.142.16.0/22",emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundForHadoopJobHistorySG","tcp",19888,19888,"10.142.16.0/22",emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundForHiveSG","tcp",10002,10002,"10.142.16.0/22",emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundForHadoopResourceMgrSG","tcp",8088,8088,"10.142.16.0/22",emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundForSparkHistoryServerSG","tcp",18080,18080,"10.142.16.0/22",emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundForGangliaSG","tcp",80,80,"10.142.16.0/22",emrmastersg)
CreateSecurityGroupIngress("EMRMasterInboundForEMRGUISG","tcp",8000,30000,"10.0.0.0/8",emrmastersg)

CreateSecurityGroupEgress("EMRMasterOutboundSG", "-1", -1, -1, "10.0.0.0/0", emrmastersg)

# Add additional Ingress and Egress rule for slave sg
CreateSecurityGroupIngress("EMRSlaveInboundFromMasterTCPSG","tcp",0,65535,emrmastersg,emrslavesg)
CreateSecurityGroupIngress("EMRSlaveInboundFromMasterUDPSG","udp",0,65535,emrmastersg,emrslavesg)
CreateSecurityGroupIngress("EMRSlaveInboundFromMasterICMPSG","icmp",-1,-1,emrmastersg,emrslavesg)
CreateSecurityGroupIngress("EMRSlaveInboundFromSlaveTCPSG","tcp",0,65535,emrslavesg,emrslavesg)
CreateSecurityGroupIngress("EMRSlaveInboundFromSlaveUDPSG","tcp",0,65535,emrslavesg,emrslavesg)
CreateSecurityGroupIngress("EMRSlaveInboundFromSlaveICMPSG","icmp",-1,-1,emrslavesg,emrslavesg)
CreateSecurityGroupIngress("EMRSlaveInboundFromServiceAccessSG","tcp",8443,8443,emrserviceaccesssg,emrslavesg)
CreateSecurityGroupIngress("EMRSlaveInboundForEMRGUISG","tcp",8000,30000,"10.0.0.0/8",emrslavesg)

CreateSecurityGroupEgress("EMRSlaveOutboundSG", "-1", -1, -1, "10.0.0.0/0", emrslavesg)

emrec2role=iam.Role(
    "EMREC2Role",
    AssumeRolePolicyDocument={
      "Statement": [{
        "Effect": "Allow",
        "Principal": {
          "Service":
          "ec2.amazonaws.com"
          },
        "Action": ["sts:AssumeRole"]
        }]
      },
    ManagedPolicyArns=[
      Join("",["arn:aws:iam::",Ref("AWS::AccountId"),":policy/CloudWatchLogsCustomerManaged"]),
      Join("",["arn:aws:iam::",Ref("AWS::AccountId"),":policy/Ec2KmsCustomerManaged"]),
      Join("",["arn:aws:iam::",Ref("AWS::AccountId"),":policy/KMSEncryptS3CustomerManaged"]),
      Join("",["arn:aws:iam::",Ref("AWS::AccountId"),":policy/KMSDecryptS3CustomerManaged"]),
      Join("",["arn:aws:iam::",Ref("AWS::AccountId"),":policy/KMSEmrCertCustomerManaged"])
      ],
    Policies=[iam.Policy(
      PolicyName="EMREC2CustomerManaged",
      PolicyDocument={
        "Version": "2012-10-17",
        "Statement": [
         {
          "Effect": "Allow",
          "Resource": "*",
          "Action": [
            "cloudwatch:*",
            "dynamodb:*",
            "ec2:Describe*",
            "elasticmapreduce:Describe*",
            "elasticmapreduce:ListBootstrapActions",
            "elasticmapreduce:ListClusters",
            "elasticmapreduce:ListInstanceGroups",
            "elasticmapreduce:ListInstances",
            "elasticmapreduce:ListSteps",
            "kinesis:CreateStream",
            "kinesis:DeleteStream",
            "kinesis:DescribeStream",
            "kinesis:GetRecords",
            "kinesis:GetShardIterator",
            "kinesis:MergeShards",
            "kinesis:PutRecord",
            "kinesis:SplitShard",
            "rds:Describe*",
            "sdb:*",
            "sns:*",
            "sqs:*"
            ]
          },
          {
            "Sid": "AWSS3BucketPermissions",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:GetObjectVersion"
            ],
            "Resource": [
               "arn:aws:s3:::elasticmapreduce/*"
            ]
          },
          {
            "Sid": "AWSS3ListBucketPermissions",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:ListAllMyBuckets"
            ],
            "Resource": [
               "*"
            ]
          },
          {
            "Sid": "DSDataS3BucketPermissions",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:GetObjectVersion"
            ],
            "Resource": [
                Join("",["arn:aws:s3:::",Ref(emr_s3_bucket_permission)]),
        		Join("",["arn:aws:s3:::",Ref(emr_archive_s3_bucket_permission)]),
        		Join("",["arn:aws:s3:::",Ref(emr_app_s3_bucket_permission)]),
            ]
          },
          {
            "Sid": "DSWorkspaceS3BucketPermissions",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:GetObjectVersion"
            ],
            "Resource": [
                Join("",["arn:aws:s3:::",Ref(emr_workspace_s3_bucket_permission)])
            ]
          },
          {
            "Sid": "AuditBucketPermissions",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:ListBucket",
                "s3:GetObjectVersion"
            ],
            "Resource": [
                Join("",["arn:aws:s3:::",Ref(emr_audit_s3_bucket_permission)])
            ]
          },
          {
            "Sid": "DSStackS3BucketPermissions",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:GetObjectVersion"
            ],
            "Resource": [
                Join("",[Ref(s3_bucket_logs_arn)]),
                Join("",[Ref(s3_bucket_stack_arn)])
            ]
          }
         ]
        }
      )
      ]
    )

template.add_resource(emrec2role)

emrec2instanceprofile=template.add_resource(iam.InstanceProfile(
  "EMREC2InstanceProfile",
  Path="/",
  Roles=[Ref("EMREC2Role")]
  ))

emrservicerole=iam.Role(
    "EMRServiceRole",
    AssumeRolePolicyDocument={
      "Statement": [{
        "Effect": "Allow",
        "Principal": {
          "Service":
          "elasticmapreduce.amazonaws.com"
          },
        "Action": ["sts:AssumeRole"]
        }]
      },
    ManagedPolicyArns=["arn:aws:iam::aws:policy/service-role/AmazonElasticMapReduceRole"]
    )

template.add_resource(emrservicerole)

emrautoscalingrole=iam.Role(
    "EMRAutoScalingRole",
    AssumeRolePolicyDocument={
      "Statement": [{
        "Effect": "Allow",
        "Principal": {
          "Service": [
            "elasticmapreduce.amazonaws.com",
            "application-autoscaling.amazonaws.com"
            ]
          },
        "Action": ["sts:AssumeRole"]
        }]
      },
    ManagedPolicyArns=["arn:aws:iam::aws:policy/service-role/AmazonElasticMapReduceRole"]
    )

template.add_resource(emrautoscalingrole)

waithandle=template.add_resource(
    cloudformation.WaitConditionHandle("waithandle")
)

waitcondition=template.add_resource(
    cloudformation.WaitCondition(
	"waitcondition",
	Count = 1,
	Handle = Ref(waithandle),
	Timeout = 3600,
	DependsOn = ["EMRClusterPhysicalResourceId"]
    )
)

class SubnetLookupLambda(cloudformation.AWSCustomObject):
    resource_type = "Custom::SubnetInfo"

    props = {
        'ServiceToken': (basestring, True),
        'SubnetNetSeg': (basestring, True),
        'OnlyOne': (basestring, True),
        'Await': (basestring, True)
    }

class GetJsonValue(cloudformation.AWSCustomObject):
    resource_type = "Custom::GetJsonValue"
    props = {
            'JsonObject': (basestring, True),
            'JsonKey': (basestring, True)
    }

class CreateEMRCluster(cloudformation.AWSCustomObject):
    resource_type = "Custom::CreateEMRCluster"
    props = {
            'ServiceToken': (basestring, True),
            'ClusterName': (basestring, True),
            "InstanceType": (basestring, True),
            "CoreInstanceCount": (basestring, True),
            "Ec2KeyName": (basestring, True),
            "ReleaseLabel": (basestring, True),
            "SubnetId": (basestring, True),
            "S3BucketLogs": (basestring, True),
            "AccountDomain": (basestring, True),
            "MasterSG": (basestring, True),
            "SlaveSG": (basestring, True),
            "ServiceAccessSG": (basestring, True),
            "LinuxBaseSG": (basestring, True),
            "BootstrapActionsFile": (basestring, True),
            "DownloadServer": (basestring, True),
            "AnsibleVarsBootstrap": (basestring, True),
            "ConfigurationFile": (basestring, True),
            "StepsFile": (basestring, True),
            "AnsibleVarsStep": (basestring, True),
            "TagsFile": (basestring, True),
            "EbsKmsArn": (basestring, True),
            "S3KmsArn": (basestring, True),
            "KmsS3CertKeyAlias": (basestring, True),
            "CertS3Location": (basestring, True),
            "JobFlowRole": (basestring, True),
            "ServiceRole": (basestring, True),
            "AutoScalingRole": (basestring, True),
            "EMRApplications": (list, True),
            "AdditionalInfo": (basestring, True),
            "MasterSG": (basestring, True),
            "SlaveSG": (basestring, True),
            "ServiceAccessSG": (basestring, True),
            "StackRepositoryPath": (basestring, True),
            "MasterEbsVolumeSize": (basestring, True),
            "MasterEbsVolumeType": (basestring, True),
            "CoreEbsVolumeSize": (basestring, True),
            "CoreEbsVolumeType": (basestring, True),
            "WaitConditionSignalURL": (basestring, True),
            "SysLevel": (basestring, True)
            }

subnetId = template.add_resource(SubnetLookupLambda(
    "subnetId",
    ServiceToken=Join("", ["arn:aws:lambda:", Ref("AWS::Region"), ":",
                           Ref("AWS::AccountId"),
                           ":function:AwsSubnetLookup"]),
    SubnetNetSeg=Ref(subnet_id),
    OnlyOne="true",
    Await="true"
))

emrcluster = template.add_resource(CreateEMRCluster(
    "EMRClusterPhysicalResourceId",
    DependsOn = [ "EMRMasterSG", "EMRSlaveSG", "EMRServiceAccessSG",
        "EMRServiceRole", "EMRAutoScalingRole", "EMREC2Role",
        "EMRMasterInboundFromMasterTCPSG", "EMRMasterInboundFromMasterUDPSG",
        "EMRMasterInboundFromMasterICMPSG", "EMRMasterInbounFromSlaveTCPSG",
        "EMRMasterInboundFromSlaveUDPSG", "EMRMasterInboundSlaveICMPSG",
        "EMRMasterInboundFromServiceAccessSG", "EMRMasterInboundForHUESG",
        "EMRMasterOutboundSG", "EMRSlaveInboundFromMasterTCPSG",
        "EMRSlaveInboundFromMasterUDPSG", "EMRSlaveInboundFromMasterICMPSG",
        "EMRSlaveInboundFromSlaveTCPSG", "EMRSlaveInboundFromSlaveUDPSG",
        "EMRSlaveInboundFromSlaveICMPSG", "EMRSlaveInboundFromServiceAccessSG",
        "EMRSlaveOutboundSG"],
    ServiceToken=Join("",
        ["arn:aws:lambda:",Ref("AWS::Region"),":",Ref("AWS::AccountId"),":function:Lambda-EMR-Cluster-Creator_func"]),
    ClusterName=Ref(cluster_name),
    InstanceType=Ref(instance_type),
    CoreInstanceCount=Ref(core_instance_count),
    Ec2KeyName=Ref(ec2_key_name),
    ReleaseLabel=Ref(release_label),
    SubnetId=GetAtt(subnetId,"SubnetId"),
    S3BucketLogs=Ref(s3_bucket_logs),
    AccountDomain=Ref(account_domain),
    BootstrapActionsFile=Ref(bootstrap_actions_file),
    DownloadServer=Ref(download_server),
    AnsibleVarsBootstrap= Ref(ansible_vars_bootstrap),
    ConfigurationFile=Ref(configurations_file),
    StepsFile=Ref(step_file),
    AnsibleVarsStep=Ref(ansible_vars_step),
    TagsFile=Ref(tags_file),
    EbsKmsArn=Ref(ebs_kms_arn),
    S3KmsArn=Ref(s3_kms_arn),
    KmsS3CertKeyAlias=Ref(kms_s3_cert_key_alias),
    CertS3Location=Ref(cert_s3_location),
    JobFlowRole=Ref(emrec2instanceprofile),
    ServiceRole=Ref(emrservicerole),
    AutoScalingRole=Ref(emrautoscalingrole),
    EMRApplications=Ref(emr_applications),
    AdditionalInfo=Ref(additional_info),
    MasterSG=Ref(emrmastersg),
    SlaveSG=Ref(emrslavesg),
    ServiceAccessSG=Ref(emrserviceaccesssg),
    LinuxBaseSG=Ref(linux_base_sg),
    StackRepositoryPath=Ref(stack_repository_path),
    MasterEbsVolumeSize=Ref(master_ebs_volume_size),
    MasterEbsVolumeType=Ref(master_ebs_volume_type),
    CoreEbsVolumeSize=Ref(core_ebs_volume_size),
    CoreEbsVolumeType=Ref(core_ebs_volume_type),
    WaitConditionSignalURL=Ref(waithandle),
    SysLevel=Ref(sys_level)
    ))

master_node_ip = template.add_resource(GetJsonValue(
    "GetJsonValuePhysicalResourceId",
    DependsOn = [ "EMRClusterPhysicalResourceId" ],
    ServiceToken=Join("", ["arn:aws:lambda:",Ref("AWS::Region"),":",Ref("AWS::AccountId"),":function:Lambda-Get-Json-Value_func"]),
    JsonObject = GetAtt(waitcondition, "Data"),
    JsonKey = '["MasterNodeIp"]'
))

master_node_dns = template.add_resource(RecordSetType(
     "MasterNodeDNS",
     DependsOn=["GetJsonValuePhysicalResourceId"],
     HostedZoneId=Ref(route53_hosted_zone_id),
     Comment="DNS name for master node ip",
     Name=Join("", [Ref(cluster_name), ".", Ref("AWS::Region"), ".", Ref(route53_hosted_zone), "."]),
     Type="A",
     TTL="300",
     ResourceRecords=[GetAtt(master_node_ip, "Value")]
))

template.add_output([
  Output(
    "EMRMasterSG",
    Description="Master group for Elastic MapReduce",
    Value=Ref(emrmastersg)
    ),
  Output(
    "EMRSlaveSG",
    Description="Slave group for Elastic MapReduce",
    Value=Ref(emrslavesg)
    ),
  Output(
    "EMRServiceAccessSG",
    Description="Service Access Security Group for Elastic MapReduce",
    Value=Ref(emrserviceaccesssg)
    ),
  Output(
    "EMREC2Role",
    Description="Role for EMR EC2 instances",
    Value=Ref(emrec2role)
    ),
  Output(
    "EMREC2InstanceProfile",
    Description="Instance Profile for EMR EC2 instances",
    Value=Ref(emrec2instanceprofile)
    ),
  Output(
    "EMRServiceRole",
    Description="EMR Service Role",
    Value=Ref(emrservicerole),
    ),
  Output(
    "EMRAutoScalingRole",
    Description="Autoscaling Role for EMR Autoscaling Services",
    Value=Ref(emrautoscalingrole)
    ),
  Output(
    "ClusterName",
    Description="The name of the EMR Cluster",
    Value=Ref(cluster_name)
    ),
  Output(
    "TargetVpc",
    Description="The VPC to create the application in",
    Value=Ref(target_vpc)
    ),
  Output(
    "InstanceType",
    Description="The instance type for the emr cluster",
    Value=Ref(instance_type)
    ),
  Output(
    "CoreInstanceCount",
    Description="The instance type for the emr cluster",
    Value=Ref(core_instance_count)
    ),
  Output(
    "Ec2KeyName",
    Description="Key name to log into instance",
    Value=Ref(ec2_key_name)
    ),
  Output(
    "ReleaseLabel",
    Description="Release of emr to use",
    Value=Ref(release_label)
    ),
  Output(
    "SubnetId",
    Description="Subnet to deploy emr into",
    Value=GetAtt(subnetId,"SubnetId")
    ),
  Output(
    "S3BucketLogs",
    Description="S3 logging location for emr",
    Value=Ref(s3_bucket_logs)
    ),
  Output(
    "AccountDomain",
    Description="Domain for emr",
    Value=Ref(account_domain)
    ),
  Output(
    "LinuxBaseSg",
    Description="Base Linux security group",
    Value=Ref(linux_base_sg)
    ),
  Output(
    "BootstrapActionsFile",
    Description="S3 location for emr bootstrap actions",
    Value=Ref(bootstrap_actions_file)
    ),
  Output(
    "ConfigurationsFile",
    Description="S3 location for emr configurations",
    Value=Ref(configurations_file)
    ),
  Output(
    "StepFile",
    Description="S3 location for emr steps",
    Value=Ref(step_file)
    ),
  Output(
    "TagsFile",
    Description="S3 location for emr tags",
    Value=Ref(tags_file)
    ),
  Output(
    "EbsKmsArn",
    Description="Arn for emr ebs kms",
    Value=Ref(ebs_kms_arn)
    ),
  Output(
    "S3KmsArn",
    Description="Arn for the s3 kms",
    Value=Ref(s3_kms_arn)
    ),
  Output(
    "KmsS3CertKeyAlias",
    Description="The kms s3 cert key alias",
    Value=Ref(kms_s3_cert_key_alias)
    ),
  Output(
    "CertS3Location",
    Description="S3 location for cert",
    Value=Ref(cert_s3_location)
    ),
  Output(
    "EMRApplications",
    Description="Applications to be installed on emr",
    Value=Ref(emr_applications)
    ),
  Output(
    "AdditionalInfo",
    Description="Additional information",
    Value=Ref(additional_info)
    ),
  Output(
    "EMRClusterPhysicalResourceId",
    Description="EMR Cluster Custom Resource Id",
    Value=Ref(emrcluster)
    ),
  Output(
    "MasterNodeWaitConditionData",
    Description="Master node wait condition data",
    Value=GetAtt(waitcondition, "Data")
  ),
  Output(
    "MasterNodeIPAddress",
    Description="Master node ip address used for console access",
    Value=GetAtt(master_node_ip, "Value")
  ),
  Output(
    "MasterNodeDNS",
    Description="Master node DNS address used for console access",
    Value=Ref(master_node_dns)
  )
 ])

def generate_template (filename, json):
    directory = os.path.abspath(os.path.join(os.path.abspath(__file__), "../..", "templates"))

    if not os.path.exists(directory):
	os.mkdir(directory, 0777)
	print('Template directory generated: %s' % directory)

    try:
	filepath = '%s/%s.json' % (directory, filename)
	file = open(filepath, 'w')
        file.write(json)
        file.close()
        print('CloudFormation Template generated: %s' % filepath)
    except Exception as e:
        raise(e)

generate_template(os.path.splitext(os.path.basename(sys.argv[0]))[0], template.to_json())