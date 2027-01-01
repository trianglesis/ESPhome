# Route 2 — direct contact on `X16` (no ESP)

**Status 2027-01-01: kept as the alternative to [route 1](ESP32_Lock.md). Not built. The user chose the ESP to control it; this route is the fallback and can be combined.**

The simplest way to reach the [main goal](Elevator_Plan.md#goal): the transfer switch's own "on generator" contact closes the controller's **backup-power input `X16`** through an isolated relay, with **no ESP**. The elevator returns to the base floor and stays out of service while the contact is closed, and works normally again when it opens.

It uses the **same input and parameters** as [route 1](ESP32_Lock.md#out-of-service-on-generator-power) (`X16` = JP9 05, `F124`=2, `F163`=0), so the two can share the wiring or run in parallel. Facts: [Elevator.md](Elevator.md#backup-power-and-locking). Shared safety, visit and measurement: [Elevator_Plan.md](Elevator_Plan.md).

## How it works

```mermaid
flowchart LR
  TS["Transfer switch<br/>'on generator' contact"] ==>|isolated relay| X16["STEP JP9-05 = X16<br/>F124=2 · F163=0"]
```

The transfer switch signals "the load is on the generator". A relay, isolated from the transfer switch, closes the dry contact on `X16`. The controller parks the car at the base floor and refuses new calls until the contact opens. No microcontroller, no network.

## Route 1 vs route 2

| | ESP controls ([route 1](ESP32_Lock.md)) | Direct contact (this route) |
| --- | --- | --- |
| Works without the ESP | No | Yes |
| Delays, manual control, several signals | Yes | No |
| Needs a free contact at the transfer switch | No, the grid can be detected another way | Yes |
| Home Assistant sees the state | Yes | Only if something else reports it |

Both use the same `X16` input and parameters, so the wiring can be changed later, or the two contacts wired in parallel (either one takes the elevator out of service).

## What it needs

| Part | Requirement |
| --- | --- |
| Transfer-switch contact | A free "on generator" dry contact at the transfer switch (gap 25). 🔴 Confirm it closes on generator, not on grid |
| Relay | Isolated, normally open, no voltage from us on `X16` |
| `X16` free | JP9 05 must be free — the [photo](ESP32_Lock.md#where-the-esp-connects-unit-a) shows JP9 densely wired, so confirm at the visit |
| Parameters | `F124`=2 (building backup power), `F163`=0 (stop at base). Set by the technician |
| Bypass | A labelled bypass switch, so the function can be switched off without touching the transfer switch |

## Rules and tests

The same [design rules](ESP32_Lock.md#rules-for-the-design) and [technician test](ESP32_Lock.md#test-with-the-technician) as route 1 apply — the action on the elevator is identical, only the source of the contact differs. In particular: **dry contact only, people first (the car must reach a floor and open the doors), fire functions stay first, and the evacuation elevator is never touched.**

## Why it is route 2, not route 1

The user decided the ESP should control the lock, so that it can add delays, manual control from Home Assistant, and report its state and failures to the manager (decision 9, [Elevator_Plan.md](Elevator_Plan.md#decisions)). This direct-contact route is kept because it needs no device and keeps working if the ESP fails — a good fallback, and a good first bench step while the ESP is being proven.
