# ce12assignment2.15

1 - To authorize an EC2 instance to retrieve secrets from AWS Secrets Manager, you must attach an IAM role to the instance with a policy that allows actions like secretsmanager:GetSecretValue for the specific secret, following least-privilege principles. If the secret uses a customer-managed key, the role also needs kms:Decrypt permission from AWS Key Management Service. In some cases (such as cross-account access), a resource-based policy on the secret must explicitly allow the role. Additionally, the EC2 instance must have network connectivity to Secrets Manager, either via the internet or a VPC endpoint. Together, these configurations enable secure, credential-free access to secrets from the EC2 instance.


2 - 
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadCartServiceSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:ap-southeast-1:123456789012:secret:prod/cart-service/credentials*"
    },
    {
      "Sid": "AllowKMSDecryptIfNeeded",
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "arn:aws:kms:ap-southeast-1:123456789012:key/YOUR-KMS-KEY-ID"
    }
  ]
}
