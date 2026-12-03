# Sandbox lesson 1: The Direct Link (Peer-to-Peer)

_Level: Beginner — BuildTheNet 3D Sandbox_

**Status: In progress.** A work-in-progress snapshot; the lesson is not complete.

Snapshot taken 2026-12-03. Built in a simulation — no physical or production equipment was involved.

## Scenario

Welcome to Cisco Simulation! Direct device-to-device communication between similar devices traditionally requires a crossover cable. Connect two PCs and establish ICMP communication.

## Objective

Place 2 PCs on canvas. Connect them with a Crossover cable. Configure IP addresses in 192.168.1.0/24 (e.g. 192.168.1.10 and 192.168.1.11). Ensure both interfaces are UP and ping between them.

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | Place 2 PCs on canvas. Connect them with a Crossover cable. Configure IP addresses in 192.168.1.0/24 (e.g. 192.168.1.10 and 192.168.1.11). Ensure both interfaces are UP and ping between them. | Not yet passing | Sandbox check |

## Result

The lesson's check does not pass on this snapshot yet:

> Connect the two PCs directly together.

## What I did

Built from an empty canvas: 2 devices and 0 cables.

- PC-1 (PC): no address, gateway 192.168.1.10
- PC-2 (PC): no address, gateway 192.168.1.11

## Topology

![Topology diagram](topology.svg)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
