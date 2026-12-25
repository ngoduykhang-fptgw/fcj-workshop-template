---
title: "Blog 3"
date: 2026-12-25
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AMAZON BRAKET: ACCESSING QUANTUM COMPUTING ON THE CLOUD

![Blog 3](/fcj-workshop-template/images/Blog3.jpg)

**Publication date:** December 25, 2026

**Publication platform:** AWS Study Group (Facebook Group)

**Team contribution:** I participated in researching the topic and developing the article content together with my team members. Hoàng Nguyễn, a member of our team, published the completed post on AWS Study Group.

**Facebook post:** [Read the published article](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2382637115834580/?rdid=xX9qRZb0GC2zrAcl&_rdc=1&_rdr#)

## 1. Introduction

Quantum computing is often associated with specialized laboratories and expensive hardware infrastructure. However, becoming familiar with this field does not necessarily require owning a quantum computer.

Amazon Braket provides on-demand access to quantum simulators and quantum processing units (QPUs). This allows developers, students, and researchers to build algorithms, run experiments, and compare results within a unified environment.

## 2. Overall Architecture

The basic operational flow is:

**Notebook or Braket SDK → Amazon Braket → Simulator or QPU → Results stored in Amazon S3**

The main components include:

- **Notebook / Braket SDK:** The environment where users write code and submit computational requests.
- **Amazon Braket:** Receives quantum tasks and coordinates their execution on the selected target device.
- **Simulator:** Simulates quantum circuits using classical computing infrastructure, making it suitable for early development and testing.
- **QPU:** Physical quantum hardware operated by third-party providers.
- **Amazon S3:** Stores task outputs for further analysis and review.

This architecture provides a unified workflow for developing quantum circuits, executing tasks, and collecting results.

## 3. Operational Workflow

A typical Amazon Braket workflow includes the following steps:

1. **Build a quantum circuit:** Implement the algorithm in Python using the Braket SDK.
2. **Test locally:** Run the circuit on a local simulator to verify its logic.
3. **Submit a task:** Select the target device and submit a quantum task through Amazon Braket.
4. **Queue and execution:** Wait for the required resources to become available, particularly when using a QPU.
5. **Retrieve results:** Read the output data stored in Amazon S3 for evaluation and analysis.

Following this process allows users to validate their algorithms before moving to more resource-intensive quantum hardware.

## 4. Device Selection: Simulator or QPU?

**Simulator:**

A simulator is suitable for learning, debugging, and validating quantum algorithms because it can provide relatively fast feedback. However, as the number of qubits increases, the computational and memory requirements of simulation can grow rapidly.

**QPU:**

A QPU executes quantum circuits on physical quantum hardware. This makes it possible to observe the effects of quantum noise and hardware constraints. Results may differ from simulator outputs, and queue waiting times are often longer. Therefore, circuits should be carefully tested on simulators before being submitted to a QPU.

## 5. Practical Applications and Implementation Considerations

Amazon Braket is useful for educational activities, optimization research, computational chemistry, and material simulation. Nevertheless, most applications are still experimental, and quantum computing has not replaced classical computers for general-purpose tasks.

Several considerations should be taken into account when implementing experiments:

- Estimate costs before running tasks on QPUs and configure budget alerts.
- Consider compliance and data security because QPU tasks are processed on infrastructure operated by third-party providers.
- Review the available device catalog and documentation before each experiment, as device availability and support may change over time.

## 6. Conclusion

Amazon Braket provides a practical way to explore quantum computing without having to bear the initial cost of building dedicated hardware infrastructure. Starting with small circuits on simulators, understanding result distributions, and then moving to experiments on real quantum hardware can help teams establish a solid foundation while the technology continues to mature.

**Reference:** [How Amazon Braket works - AWS Documentation](https://docs.aws.amazon.com/braket/latest/developerguide/braket-how-it-works.html)
