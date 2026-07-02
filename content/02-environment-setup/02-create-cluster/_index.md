---
title: "Create a Cluster"
date: 2026-07-02
weight: 2
chapter: false
pre: " <b> 2.2. </b> "
---

A cluster is the group of servers that hosts your databases. For this workshop you will create a free **M0** cluster.

## Deploy Your Cluster

1. From the **Project Overview** page, click **Create a cluster**.
2. On the deployment page, select **Free** (M0).

![Cluster template selection](_assest/deploy-cluster-templates.webp)

3. Choose your preferred cloud provider and region. Select a region close to you for lower latency.
4. Enter a cluster name, for example `VectorSearchWorkshop`.
5. Make sure **Preload sample dataset** is selected. This loads the `sample_mflix` dataset automatically.

![Cluster name and region configuration](_assest/deploy-cluster-configured.webp)

6. Click **Create Deployment**.

Atlas provisions the cluster. This usually takes a few minutes. While you wait, Atlas shows the **Security Quickstart** screen where you will create a database user and configure network access.

{{% notice info %}}
M0 clusters do not require a payment method. If Atlas asks for billing information because you selected a paid tier, go back and choose the Free tier.
{{% /notice %}}
