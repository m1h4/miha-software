---
title: "Insomnia help and support"
description: "How to keep your Mac awake, restore normal sleep, set a battery limit and remove password-free switching."
date: "2026-12-18T00:00:00+01:00"
params:
  headline: "Help and support"
  eyebrow: "Insomnia · Mac"
---

## Install Insomnia

Open the ZIP file, drag Insomnia to your Applications folder, then open it from there. The same download works on Apple silicon and Intel Macs running macOS 26.5 or later.

## Where is Insomnia?

Insomnia runs in the menu bar. Click the moon or the eye to open the menu. Choose **Launch at Login** if you want Insomnia to start when you sign in.

- A **moon** means your Mac can sleep normally.
- An **eye** means sleep is disabled, even with the lid closed.
- An **eye with a warning** means sleep is disabled on battery power. The battery percentage appears alongside it when available.

## How do I restore normal sleep?

Uncheck **Disable Sleep** and look for the moon. Your usual sleep settings now apply. Quitting Insomnia alone leaves the system setting unchanged and stops battery monitoring.

To turn off just the display, choose **Sleep Display**. The shortcut **Control–Command–S** takes precedence over the same shortcut in other apps while Insomnia is running. If the shortcut is missing from the menu, another app may already be using it. Screen locking follows your macOS Lock Screen settings.

## Why does macOS ask for an administrator password?

Changing system sleep requires administrator approval. You can approve each change or choose **Set Up Password-Free Switching…** once. This adds a rule that lets programs running under your Mac account turn system sleep on or off without another password prompt. The rule covers only those two commands.

## Automatic switching

Enable **Turn Sleep On at Low Battery** and pick **Low Battery Level**. The default is 20%. Leave Insomnia running with password-free switching enabled. At or below that level on battery power, Insomnia restores normal sleep and prevents you from disabling it again until you plug in or charge above the limit.

Without password-free switching, Insomnia can only remind you to turn sleep back on. Allow notifications in **System Settings → Notifications → Insomnia**. **Warn When on Battery** alerts you when you unplug while sleep is disabled.

## Removing Insomnia

First uncheck **Disable Sleep** and **Launch at Login**. Choose **Remove Password-Free Switching…** if shown, then quit Insomnia and move it to the Trash. Deleting the app alone leaves the rule in place. If another app supplied the rule, remove it through that app.

## Get in touch

Email {{< contact-email >}} with your macOS version, what the first two lines of the menu say and what you expected to happen. Keep passwords out of your message.
