# Intelligent routing and quality of service in SDN–MPLS networks

[العربية](ar.md) · [English](en.md) · [Türkçe](tr.md)

Doctoral research by Yahya Ali Alali in Computer Engineering at Istanbul University-Cerrahpaşa, supervised by **Prof. Dr. Derya Yıltaş Kaplan**.

![Conceptual illustration of network paths](https://yahyaalali.com/images/editorial/routing-paths-r3.webp)

## Research question

When does changing a path help applications sharing network resources? Real-time communication depends on timely packet delivery, while bulk transfers need sufficient capacity. This research examines how routing decisions can account for quality of service, resource use, and route stability as traffic conditions change.

## Proposed architecture

SDN separates control decisions from packet forwarding. MPLS carries packets along the selected path. Validated measurements and a short-term LSTM traffic forecast inform the network state. MaskablePPO uses that state to choose among permitted actions, including retaining the current path. When the policy selects an eligible alternative, an OS-Ken control application programs Open vSwitch forwarding rules through OpenFlow 1.3. Application traffic stays in the data plane. Measurements feed back into monitoring, and the reward is used to update the policy during training.

## Evaluation and scope

The study uses Mininet and Linux to compare the proposed system with single-path OSPF-SP and equal-cost multipath OSPF-ECMP under matched conditions. The evaluation considers latency, packet loss, and goodput alongside routing stability and the cost of changing paths. Controlled distributed load supports resilience and service-continuity evaluation. Isolating the contribution of forecasting or learning requires controlled comparisons, and generalization depends on the test topology, traffic, hardware, and measurement conditions.

The [introduction to software-defined networking](https://yahyaalali.com/en/content-library/article/software-defined-networking-sdn/) provides background on the separation of control and forwarding.

[Thesis page and interactive architecture](https://yahyaalali.com/en/research/phd-routing/) · [Back to selected work](../../README.md)
