```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub
    participant M as Manage
    participant M2 as Manage2
    participant M3 as Manage3
    participant AMA as Auto-Merge Action
    participant CB as Client Branches
    participant ED as ECS-Deploy Action
    participant ECR as AWS ECR
    participant ECS as ECS Task Definition

    Dev->>GH: Commit to master
    par Flow 1: Manage Webhook
        GH->>M: Send webhook to Manage
        M->>M: Run new code
        M->>M2: Send webhook to Manage2
        M->>M3: Send webhook to Manage3
        M2->>M2: Run new code
        M3->>M3: Run new code
    and Flow 2: Auto-Merge & Deployment
        GH->>AMA: Trigger auto-merge action
        AMA->>CB: Merge master into client branches
        CB->>ED: Trigger ecs-deploy-release action
        ED->>ECR: Build, tag, and push images to AWS ECR
        ED->>ECS: Download and deploy new ECS task definition
    end
```