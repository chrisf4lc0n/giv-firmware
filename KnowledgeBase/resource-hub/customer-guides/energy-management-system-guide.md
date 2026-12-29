# Energy Management System Guide

- Source: https://givenergy.com/resource-hub/customer-guides/energy-management-system-guide/
- Scraped: 2026-12-29 (givenergy.com resource hub)

---

[ Back to Resource Hub ](/resource-hub/)

# Energy Management System Guide

  * [Customer Guides](https://givenergy.com/resource-hub/customer-guides/)

## 

This guide explains how to configure customer-accessible EMS (Energy Management System) settings using the GivEnergy App or Monitoring Portal. Correct configuration helps minimise grid usage, reduce energy costs, and ensure your battery system behaves as expected.

### What Is the EMS and How Does It Work?

The EMS is a communication and control layer that coordinates your inverters, batteries, and meters. It monitors:

  * Grid import and export
  * Solar (PV) generation
  * Battery state of charge (SOC)
  * Optional heat-pump or load metering (if installed)

Using this information, the EMS instructs each inverter how much power to charge or discharge, while keeping batteries balanced across the system.

### How to Access EMS Settings

#### Using the Monitoring Portal

Navigate to:

![](https://givenergy.com/wp-content/uploads/2026/04/ems-my-inverter.png)

Dashboard → Inverters

![](https://givenergy.com/wp-content/uploads/2026/04/ems-general-settings.png)

Select the inverter card to open the EMS settings page

#### Using the GivEnergy App

From the home screen:

![](https://givenergy.com/wp-content/uploads/2026/04/ems-app-settings.png)

  * Select the **cog icon** in the top-right corner
  * This opens the inverter and EMS settings page

### Setting Up Timed Charge

Timed Charge allows your battery to charge during low-cost electricity periods.

![](https://givenergy.com/wp-content/uploads/2026/04/ems-timed-charge.png)  
**Important rules:**

  * Charge times must sit within a single 24-hour day
  * Charge slots cannot cross midnight

If your tariff spans midnight (for example 23:30–05:30), split it into two slots:

  * **Charge Slot 1:** 23:30 → 23:59
  * **Charge Slot 2:** 00:00 → 05:30

This applies equally in the App and the Portal.

![](https://givenergy.com/wp-content/uploads/2026/04/ems-timed-charge-app.png)

### Setting Up Timed Discharge

Timed Discharge controls when the battery supplies energy to your home.

![](https://givenergy.com/wp-content/uploads/2026/04/ems-timed-discharge.png)

  * Discharge times must also remain within a single 24-hour period
  * Multiple discharge slots can be used throughout the day
  * Timed Discharge is overridden by Timed Charge or Timed Export

Example configuration:

  * **Slot 1:** 00:00–05:00 → Target SOC: 4%
  * **Slot 2:** 05:00–16:00 → Target SOC: 60%
  * **Slot 3:** 16:00–23:59 → Target SOC: 4%

Once the target SOC is reached, the system will revert to grid use but will still charge from excess solar if available.

### ![](https://givenergy.com/wp-content/uploads/2026/04/ems-timed-discharge-app.png)  
Setting Up Timed Export

Timed Export allows you to export stored energy during high-value export periods.

#### ![](https://givenergy.com/wp-content/uploads/2026/04/ems-timed-export.png)

#### Key points:

  * Timed Export overrides Timed Discharge
  * Once the export target is reached, the system will not resume discharge automatically
  * You must manually reset the export slot to return to normal discharge behaviour

Example:

  * Export window: 16:00–19:00
  * Export target SOC: 33%

Export duration depends on:

  * Total battery capacity
  * Current SOC
  * Configured export power per inverter

Higher stored energy allows export for longer periods at full power.

![](https://givenergy.com/wp-content/uploads/2026/04/ems-timed-export-app.png)

### Best-Practice Tips

  * Align charge slots with your cheapest tariff periods
  * Use discharge targets to protect battery longevity
  * Adjust export targets seasonally as usage and generation change
  * Make small changes and observe behaviour before refining further

When to Contact Support

Contact GivEnergy Support or your installer if:

  * Schedules do not apply as expected
  * The system does not follow configured charge or discharge behaviour
  * You are unsure whether your tariff structure is compatible with your settings

### Related Resources

[GivEnergy App Guide ](https://givenergy.com/resource-hub/customer-guides/givenergy-app-guide/) [GivEnergy Portal Guide ](https://givenergy.com/resource-hub/customer-guides/givenergy-portal-guide/) [Help In Choosing The Best Tariff For Your Battery System ](https://givenergy.com/resource-hub/customer-guides/help-in-choosing-the-best-tariff-for-your-battery-system/) [Why is my GivEnergy System Also Using the Grid Occasionally? ](https://givenergy.com/resource-hub/customer-guides/why-is-my-givenergy-system-also-using-the-grid-occasionally/)
