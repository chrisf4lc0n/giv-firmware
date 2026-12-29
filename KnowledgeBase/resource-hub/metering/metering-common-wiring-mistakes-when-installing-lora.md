# Metering – Common Wiring Mistakes When Installing LoRa

- Source: https://givenergy.com/resource-hub/installer-guides/metering-common-wiring-mistakes-when-installing-lora/
- Scraped: 2026-12-29 (givenergy.com resource hub)

---

[ Back to Resource Hub ](/resource-hub/)

# Metering - Common Wiring Mistakes When Installing LoRa

  * [Installer Guides](https://givenergy.com/resource-hub/installer-guides/)
  * [Metering](https://givenergy.com/resource-hub/metering/)

## 

### Common Errors

**Mistake:** Using wires from two different pairs

**Description:** Mixing pairs causes signal imbalance and data loss.

**Corrective Action:** Use only **one** twisted pair for both A and B.

* * *

**Mistake:** Reversing polarity (A ↔ B)

**Description:** Causes no data transmission or erratic readings.

**Corrective Action:** Ensure **white → A (+), colour → B (–).**

* * *

**Mistake:** Loose or incomplete terminations

**Description:** Poor connections result in intermittent LoRa communication.

**Corrective Action:** Check terminals are securely fastened.

* * *

If your LoRa device is not communicating with the inverter or meter, wiring may be the cause. This article explains how to diagnose and correct it.

### Symptoms of Incorrect Wiring

  * No data displayed in monitoring portal.
  * Meter readings not updating.
  * Inverter showing “LoRa Disconnected” or “Comm Error”.

### Quick Diagnostic Steps

  * **Power off** the inverter before inspection.
  * Check that **LoRa A** is connected to **Meter + (10)**.
  * Check that **LoRa B** is connected to **Meter – (9)**.
  * Confirm that **white = A** and **colour = B** throughout the run.
  * Verify that both A and B wires are from the **same twisted pair**.

### Corrective Actions

  * Re-terminate any loose connections.
  * Replace damaged or mixed-pair cables.
  * Reset and reconnect after ensuring correct polarity.
