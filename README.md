# Multi LLM Gateway on AWS

> [!WARNING]
> **Security notice: this sample is no longer maintained and will be archived. Do not deploy it.**
>
> A security issue was reported through the AWS Vulnerability Disclosure Program. In the current code:
> - The `/register` endpoint issues an API key for any AWS access key ID supplied by the caller, without verifying that the caller controls that key.
> - The LiteLLM master key is hardcoded in the sample.
> - The load balancer is created as internet-facing.
>
> As a result, the per-department authentication, billing and rate-limiting described below are not enforced. If you have deployed this sample, delete the stack, or at minimum restrict network access to the load balancer and rotate the LiteLLM master key.
>
> Thanks to security researcher **oli**, who reported this issue through the AWS Vulnerability Disclosure Program on HackerOne.

This solution leverages Bedrock interfaces to enhance interactions with multiple models, offering playground for partner models. It supports AWS China accounts, ensuring stable and consistent aws SDK interaction experiences and user cumulative billing and rate limiting capabilities.

This solution is also aimed for customers wishing data storing within their own AWS account. It offers token statistics and billing features customized for various departments. Furthermore, this solution supports authentication and rate limiting based on IAM users AK.
