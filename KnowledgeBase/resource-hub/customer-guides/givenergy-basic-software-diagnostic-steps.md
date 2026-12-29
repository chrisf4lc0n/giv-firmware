# GivEnergy Basic Software Diagnostic Steps

- Source: https://givenergy.com/resource-hub/customer-guides/givenergy-basic-software-diagnostic-steps/
- Scraped: 2026-12-29 (givenergy.com resource hub)

---

[ Back to Resource Hub ](/resource-hub/)

# GivEnergy Basic Software Diagnostic Steps

  * [Customer Guides](https://givenergy.com/resource-hub/customer-guides/)

## 

This guide helps you carry out basic software diagnostics when your GivEnergy system behaves unexpectedly for example: unusual charging or discharging, schedules not working as intended, or if the battery is paused. These checks help eliminate common causes and prepare useful information for your installer or GivEnergy Support.

### Before You Start

  * Temporarily disable any external control systems:
    * Energy supplier integrations
    * Home Assistant or other third-party optimisers
  * You will need your GivEnergy Portal login (same credentials as the app).

### Step 1 - Reset Charge/Discharge Schedules to Default

Resetting schedules helps rule out conflicting timings or legacy settings.

  1. Open a web browser and go to givenergy.cloud.
  2. Sign in using your usual app credentials.
  3. On the left menu, select My Inverter and expand the card.![](https://givenergy.com/wp-content/uploads/2026/04/my-inverter-card-expanded.png)
  4. Open the **settings** tab ![](https://givenergy.com/wp-content/uploads/2026/04/open-settings-tab.png)
  5. Scroll to find **Reset settings to default** beneath Time Charge/Time Discharge ![](https://givenergy.com/wp-content/uploads/2026/04/reset-settings-to-default.png)
  6. Click **Reset settings to default** , then click **Submit**. ![](https://givenergy.com/wp-content/uploads/2026/04/reset-settings-to-default-submit.png)

This clears all scheduled charge/discharge slots so you can test the system without conflicting settings.

### Step 2 - Verify the Battery Isn't Paused

  1. On the inverter card, click the right-hand **Settings** cog. ![](https://givenergy.com/wp-content/uploads/2026/04/verify-battery-not-paused-settings.png)
  2. Select **Remote Control**.
  3. At the top of the page, click **Battery**. ![](https://givenergy.com/wp-content/uploads/2026/04/verify-battery-not-paused-battery.png)  _Note: This may not appear for Generation 1 batteries_
  4. Find **Pause Battery**. ![](https://givenergy.com/wp-content/uploads/2026/04/verify-battery-not-paused-pause-battery.png)
  5. Click the circular **Refresh** icon to fetch the current setting.

**Expected result:** It should show **Not paused**.

If it does not:

  1. Use the dropdown to select **Not Paused**. ![](https://givenergy.com/wp-content/uploads/2026/04/verify-battery-not-paused-dropdown.png)
  2. Click the triangle **submit** icon to apply. ![](https://givenergy.com/wp-content/uploads/2026/04/verify-battery-not-paused-submit.png)
  3. Wait 10-15 seconds.
  4. Click **Refresh** again to confirm it remains **Not paused**. ![](https://givenergy.com/wp-content/uploads/2026/04/verify-battery-not-paused-refresh.png)

### Step 3 - Check Logs for Plain-Text Errors

  1. At the top of the Remote Control page, click **Jump to logs**. ![](https://givenergy.com/wp-content/uploads/2026/04/plain-text-error-logs.png)
  2. Change the time window from **24 hours** to a longer period such as **1 month**. ![](https://givenergy.com/wp-content/uploads/2026/04/plain-text-error-time-window.png)
  3. Scan for clear text messages indicating issues (e.g., “Battery voltage is low”). ![](https://givenergy.com/wp-content/uploads/2026/04/plain-text-error-check-logs.png)
  4. Record any messages including exact text, date, and time.

### Step 4 - Retest System Behaviour

  * With schedules reset and the battery confirmed as **Not paused** , observe whether the system returns to normal behaviour.
  * If behaviour stabilises, re-enter your preferred charge/discharge times in the Portal **Settings** tab or via the app.

### When to Escalate

If the battery still behaves unexpectedly after:

  * Resetting schedules,
  * Confirming the battery is Not paused,
  * Reviewing logs for errors,

and you have already completed any necessary hardware checks, contact your installer or GivEnergy Support. Include:

  * Confirmation that schedules were reset
  * Confirmation that the battery shows Not paused
  * A short description of the problem
  * Relevant log entries (exact text and timestamps)

Send this information to support@givenergy.co.uk.

### Tips

  * Think of this as “basic maintenance” before deeper troubleshooting.
  * The Portal reset is more thorough than the App — always use the Portal for diagnostics.
  * Re-enable external controls only after confirming your system works normally.
  * Add external controls back one at a time to identify which one causes the issue.
