---
title: "Configure Network Access"
date: 2026-07-02
weight: 3
chapter: false
pre: " <b> 2.3. </b> "
---

Atlas only allows connections from IP addresses that you explicitly add to the project's IP Access List. The recommended approach for this workshop is to add your current IP address.

## Add Your Current IP Address

1. In the left navigation pane, click **Database & Network Access**, then open the **IP Access List** tab.

![Network Access page](_assest/network-access-page.webp)

2. Click **Add IP Address**.
3. Click **Add Current IP Address**.
4. Add a comment such as `my current ip`.
5. Click **Confirm**.

After a few moments the entry appears in the list with status **Active**.

## Alternative: Allow All IP Addresses

If your public IP changes frequently, or if you run the workshop from multiple networks, you can allow connections from any IP address.

{{% notice warning %}}
Allowing `0.0.0.0/0` exposes your cluster to the entire public internet. Only use this option for learning, and remove the rule as soon as the workshop ends. Never use `0.0.0.0/0` in production.
{{% /notice %}}

1. In the **IP Access List** tab, click **Add IP Address**.
2. Enter `0.0.0.0/0` in the **Access List Entry** field.
3. Add a comment such as `allow all`.

![Add IP allow-all entry](_assest/add-ip-allow-all.webp)

4. Click **Confirm**.

The entry appears in the list with status **Active**.

![IP Access List with allow-all entry](_assest/ip-access-list-allow-all.webp)

Remember to delete the `0.0.0.0/0` entry when you finish the workshop.
