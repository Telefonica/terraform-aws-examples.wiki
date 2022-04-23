
Template
Hello {{name}}!

{% if test -%}
    How are you?
{%- endif %}
Render
# Scan of terraform: telefonica/terraform-aws-examples

***

## Summary

| Severity | Number of vulnerabilities |
|---|---|
| CRITICAL | 2 |
| HIGH | 3 |
| MEDIUM | 1 |
| LOW | 3 |

***


## Vulnerabilities
| Severity | ID | Filename | Title | Impact | Resolution |
|---|---|---|---|---|---|
|CRITICAL|[aws-vpc-no-public-egress-sgr](https://aquasecurity.github.io/tfsec/v1.18.0/checks/aws/vpc/no-public-egress-sgr/)|[main.tf](https://github.com/telefonica/terraform-aws-examples/blob/main.tf#L54-L54)|Security group rule allows egress to multiple public internet addresses.|Your port is egressing data to the internet|Set a more restrictive cidr range|
|CRITICAL|[aws-vpc-no-public-ingress-sgr](https://aquasecurity.github.io/tfsec/v1.18.0/checks/aws/vpc/no-public-ingress-sgr/)|[main.tf](https://github.com/telefonica/terraform-aws-examples/blob/main.tf#L47-L47)|Security group rule allows ingress from public internet.|Your port exposed to the internet|Set a more restrictive cidr range|
|HIGH|[aws-ec2-enable-at-rest-encryption](https://aquasecurity.github.io/tfsec/v1.18.0/checks/aws/ec2/enable-at-rest-encryption/)|[main.tf](https://github.com/telefonica/terraform-aws-examples/blob/main.tf#L17-L33)|Root block device is not encrypted.|The block device could be compromised and read from|Turn on encryption for all block devices|
|HIGH|[aws-ec2-enforce-http-token-imds](https://aquasecurity.github.io/tfsec/v1.18.0/checks/aws/ec2/enforce-http-token-imds/)|[main.tf](https://github.com/telefonica/terraform-aws-examples/blob/main.tf#L17-L33)|Instance does not require IMDS access to require a token|Instance metadata service can be interacted with freely|Enable HTTP token requirement for IMDS|
|HIGH|[aws-vpc-no-default-vpc](https://aquasecurity.github.io/tfsec/v1.18.0/checks/aws/vpc/no-default-vpc/)|[main.tf](https://github.com/telefonica/terraform-aws-examples/blob/main.tf#L35-L39)|Default VPC is used.|The default VPC does not have critical security features applied|Create a non-default vpc for resources to be created in|
|MEDIUM|[aws-iam-enforce-mfa](https://aquasecurity.github.io/tfsec/v1.18.0/checks/aws/iam/enforce-mfa/)|[user-group.tf](https://github.com/telefonica/terraform-aws-examples/blob/user-group.tf#L13-L15)|Multi-Factor authentication is not enforced for group|User accounts are more vulnerable to compromise without multi factor authentication activated|Use terraform-module/enforce-mfa/aws to ensure that MFA is enforced|
|LOW|[aws-vpc-add-description-to-security-group](https://aquasecurity.github.io/tfsec/v1.18.0/checks/aws/vpc/add-description-to-security-group/)|[main.tf](https://github.com/telefonica/terraform-aws-examples/blob/main.tf#L40-L56)|Security group explicitly uses the default description.|Descriptions provide context for the firewall rule reasons|Add descriptions for all security groups|
|LOW|[aws-vpc-add-description-to-security-group-rule](https://aquasecurity.github.io/tfsec/v1.18.0/checks/aws/vpc/add-description-to-security-group-rule/)|[main.tf](https://github.com/telefonica/terraform-aws-examples/blob/main.tf#L50-L55)|Security group rule does not have a description.|Descriptions provide context for the firewall rule reasons|Add descriptions for all security groups rules|
|LOW|[aws-vpc-add-description-to-security-group-rule](https://aquasecurity.github.io/tfsec/v1.18.0/checks/aws/vpc/add-description-to-security-group-rule/)|[main.tf](https://github.com/telefonica/terraform-aws-examples/blob/main.tf#L43-L48)|Security group rule does not have a description.|Descriptions provide context for the firewall rule reasons|Add descriptions for all security groups rules|
***
Date: 2022-04-23
Settings
Show whitespaces
Use dummy values JSON YAML
Values
{
    "name": "John",
    "test": true
}
Custom Filters

    leetify: Leetify text ('a' becomes '4', 'e' becomes '3', etc.)

