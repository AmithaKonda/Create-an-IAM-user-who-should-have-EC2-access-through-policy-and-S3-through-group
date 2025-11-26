link : https://youtu.be/triPcQZ80_8
This setup creates an IAM user who receives EC2 access through a directly attached IAM policy and S3 access through an IAM group.
The EC2 permissions are added directly to the user, while S3 permissions are inherited from the group.
Additionally, IAM Roles can be used for Role-Based Access Control (RBAC), allowing EC2 instances to securely access AWS services without storing access keys.
