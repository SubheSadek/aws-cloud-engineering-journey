# Configure MFA and Billing Alerts

## 1. Multi-Factor Authentication (MFA)
MFA adds an extra layer of security to your AWS account. Even if someone knows your password, they still need a second verification code to log in.

- Enable MFA on the AWS root account.
- Use an authenticator app (e.g., Google Authenticator).
- Enable MFA for IAM users with console access.

## 2. AWS Billing Alerts
Billing alerts notify you when your AWS spending reaches a defined threshold, helping you detect unexpected costs.

**How it works:**
1. Enable CloudWatch billing alerts in Billing preferences.
2. Create a CloudWatch alarm using the `EstimatedCharges` metric.
3. Set a spending threshold (e.g., $20).
4. Create an SNS topic and subscribe your email.
5. Connect SNS to the CloudWatch alarm.

When spending exceeds your threshold, AWS sends an email notification.

> **Note:** Billing alerts notify you about spending; they do not automatically stop AWS resources. Billing data may also be delayed.

## Goal
- Secure the AWS account with MFA.
- Monitor AWS spending.
- Receive email notifications for unexpected costs.