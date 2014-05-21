{
    "stack_name": "s",
    "template": {
        "AWSTemplateFormatVersion": "2010-09-09",
        "Description": "AWS CloudFormation Sample .",
        "Resources": {
            "WebServerGroup": {
                "Type": "AWS::AutoScaling::AutoScalingGroup",
                "Properties": {
                    "AvailabilityZones": [
                        "nova",
                        "internal"
                    ],
                    "LaunchConfigurationName": {
                        "Ref": "LaunchConfig"
                    },
					"LoadBalancerNames":["LoadBalancer"],
                    "MinSize": "1",
                    "MaxSize": "3",
                    "Tags": [
                        {
                            "Key": "metering.server_group",
                            "Value": "WebServerGroup"
                        }
                    ]
                }
            },
            "WebServerScaleUpPolicy": {
                "Type": "AWS::AutoScaling::ScalingPolicy",
                "Properties": {
                    "AdjustmentType": "ChangeInCapacity",
                    "AutoScalingGroupName": {
                        "Ref": "WebServerGroup"
                    },
                    "Cooldown": "60",
                    "ScalingAdjustment": "1"
                }
            },
            "WebServerScaleDownPolicy": {
                "Type": "AWS::AutoScaling::ScalingPolicy",
                "Properties": {
                    "AdjustmentType": "ChangeInCapacity",
                    "AutoScalingGroupName": {
                        "Ref": "WebServerGroup"
                    },
                    "Cooldown": "60",
                    "ScalingAdjustment": "-1"
                }
            },
            "IncomingAlarmHigh": {
                "Type": "OS::Ceilometer::Alarm",
                "Properties": {
                    "description": "Scale-up",
                    "meter_name": "cpu_util",
                    "statistic": "avg",
                    "period": "60",
                    "evaluation_periods": "1",
                    "threshold": "10",
                    "repeat_actions": true,
                    "alarm_actions": [{
                        "Fn::GetAtt": [
                            "WebServerScaleUpPolicy",
                            "AlarmUrl"
                        ]
                    }],
                    "matching_metadata": {
                        "metadata.user_metadata.groupname": {
                            "Ref": "WebServerGroup"
                        }
                    },
                    "comparison_operator": "gt"
                }
            },
            "IncomingAlarmLow": {
                "Type": "OS::Ceilometer::Alarm",
                "Properties": {
                    "description": "Scale-down",
                    "meter_name": "cpu_util",
                    "statistic": "avg",
                    "period": "60",
                    "evaluation_periods": "1",
                    "threshold": "10",
                    "repeat_actions": true,
                    "alarm_actions": [{
                        "Fn::GetAtt": [
                            "WebServerScaleDownPolicy",
                            "AlarmUrl"
                        ]
                    }],
                    "matching_metadata": {
                        "metadata.user_metadata.groupname": {
                            "Ref": "WebServerGroup"
                        }
                    },
                    "comparison_operator": "lt"
                }
            },
            "LaunchConfig": {
                "Type": "AWS::AutoScaling::LaunchConfiguration",
                "Properties": {
                    "ImageId": "53551784-afd5-4b60-bfff-132aa8b8c43a",
                    "InstanceType": "m1.small",
                    "BlockDeviceMappings":[
                    {
                        "DeviceName":"/dev/sda1",
						"VolumeSize":"1"
                    }
                    ]
                }
            },
			"LoadBalancer": {
				"Type": "OS::heat::HWLB",
				"Properties" : {
					"Description": "lb",
					"Instances" : [],
					"HWLB_Ak" : "53551784-afd5-4b60-bfff",
					"HWLB_Sk" : "53551784-afd5-4b60-bfff",
					"HWLB_path" : "/v1/signal/",
					"HWLB_host" : "127.0.0.1:8000",
					"HWLB_protocol" : "http",
					"Version" : "1"
					}
				}
			}
        }
    
}