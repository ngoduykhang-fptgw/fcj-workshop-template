---
title: "Blog 1"
date: 2026-12-25
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS FAULT INJECTION SERVICE: ENHANCING SYSTEM RESILIENCE THROUGH CONTROLLED CHAOS ENGINEERING

![Blog 1](/fcj-workshop-template/images/Blog1.jpg)

**Publication date:** December 25, 2026

**Publication platform:** AWS Study Group (Facebook Group)

**Team contribution:** I participated in researching the topic and developing the article content together with my team members. Hoàng Nguyễn, a member of our team, published the completed post on AWS Study Group.

## 1. Introduction

In distributed systems, unexpected incidents such as instance failures, network bandwidth degradation, or increased database latency can directly affect user experience and service availability.

Traditional functional testing helps verify whether an application performs its business logic correctly. However, it does not always assess how the infrastructure and application respond when failures occur.

AWS Fault Injection Service (AWS FIS) is a managed service that enables fault injection experiments on AWS workloads. It is a core tool for implementing Chaos Engineering, an approach that deliberately introduces controlled failures to identify architectural weaknesses before they affect users.

## 2. Overall Architecture

A typical AWS FIS experiment involves the following components:

- **Experiment Template:** Defines the experiment's actions, target resources, and stop conditions.
- **AWS Fault Injection Service:** Orchestrates and executes the selected fault scenarios.
- **Target resources:** AWS resources selected for the experiment, such as Amazon EC2 instances.
- **AWS Identity and Access Management (IAM) Role:** Provides AWS FIS with the permissions required to perform the experiment. Permissions should follow the principle of least privilege.
- **Amazon CloudWatch:** Collects metrics and monitors system behavior during the experiment. CloudWatch alarms can also be configured as stop conditions.

The general workflow is:

**Experiment Template → AWS FIS → Target Resources → Amazon CloudWatch Monitoring**

This architecture allows teams to introduce controlled failures while observing how the system responds.

## 3. Experiment Workflow

A basic AWS FIS experiment can be organized into the following steps:

1. **Identify the steady state:** Determine the normal operating condition of the system and select metrics to monitor, such as latency and error rate.
2. **Form a hypothesis:** Define the expected system behavior. For example, the application should remain accessible after an EC2 instance is stopped.
3. **Configure an experiment template:** Select the actions, target resources, and stop conditions for the experiment.
4. **Run and monitor the experiment:** Execute the experiment and observe system metrics through monitoring tools such as Amazon CloudWatch.
5. **Evaluate the results:** Compare actual behavior with the initial hypothesis, identify weaknesses, and make improvements before repeating the experiment.

Following this process helps teams understand whether their systems can maintain the expected level of service when failures occur.

## 4. Choosing the Experiment Environment: Test or Production?

Choosing an appropriate environment is important when conducting fault injection experiments.

### Test, Staging, or QA Environment

A non-production environment is generally a suitable starting point because it reduces the risk of affecting real users.

It can be used to:

- Become familiar with AWS FIS and its experiment configuration.
- Validate experiment templates and CloudWatch alarms.
- Identify potential issues before conducting experiments in production.

However, test environments may differ from production in terms of scale, workload, and traffic patterns. Therefore, their results may not fully represent actual production behavior.

### Production Environment

Production experiments provide a more realistic view of system behavior under actual workloads and user traffic.

However, they should only be conducted when the necessary safeguards are ready, including:

- Reliable monitoring and alerting.
- Appropriate rollback and recovery procedures.
- Approval and coordination with relevant stakeholders.
- A low-traffic experiment window and an on-call response team.

The environment should be selected according to the experiment's objectives and the team's readiness to manage potential risks.

## 5. Practical Applications and Implementation Considerations

AWS FIS can support several practical resilience-testing scenarios, including:

- Verifying whether Auto Scaling responds appropriately when an instance becomes unavailable.
- Measuring database failover time.
- Checking whether monitoring alarms are triggered promptly when abnormal conditions occur.
- Practicing incident response procedures through controlled failure scenarios.

Safety should be considered throughout the experiment:

- Configure CloudWatch alarms as stop conditions where appropriate.
- Keep the experiment's blast radius small by targeting only the resources required.
- Use resource tags to identify and select experiment targets accurately.
- Save experiment reports and observations for later analysis.
- Prepare recovery procedures in advance. Stopping an AWS FIS experiment does not necessarily restore every affected resource to its previous state, so manual or automated recovery may still be required.

These precautions help teams conduct experiments in a controlled manner and reduce the likelihood of unintended impact.

## 6. Conclusion

AWS Fault Injection Service provides a practical way to test system resilience proactively through controlled failure experiments. Instead of waiting for incidents to reveal weaknesses, teams can use Chaos Engineering to evaluate how their systems respond under different failure conditions.

A sensible approach is to start with simple experiments, understand the service and its safeguards, and gradually expand the scope as the team's experience grows. By using experiment results as evidence, teams can make more informed improvements to system resilience rather than relying solely on theoretical assumptions.

## Publication

The article was published on AWS Study Group by Hoàng Nguyễn, a member of our team.

[View the published Facebook post](https://web.facebook.com/groups/awsstudygroupfcj/permalink/2382576232507335/?rdid=AJsGSGAEqwwkr5JE)

<!-- Add the article image or architecture diagram here. -->

## Reference

- [AWS Fault Injection Service - What is AWS FIS?](https://docs.aws.amazon.com/fis/latest/userguide/what-is.html#AWS)
