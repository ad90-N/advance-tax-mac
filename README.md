# Advance Tax

If you've sold shares from your RSUs or ESPP this year, working out the advance tax is a chore. You have to match each sale to the right lot, look up the SBI rate, and then figure out how much is due by which date. I made this small Mac app to do that part for you.

It's built around one company's shares and payroll documents, so it's only for people I've sent this link to. If you found this page some other way, it won't give you the right numbers.

It covers financial year 2026–27 and is for Indian residents on the new tax regime.

## Installing it

You'll need a Mac with an M1 chip or later, running macOS 11 or newer. It won't work on Intel Macs or Windows. I've only tested it on macOS 15.6.1, so tell me if yours behaves differently.

1. Go to the [Releases page](https://github.com/ad90-N/advance-tax-mac/releases). Under **Assets**, download the ZIP that starts with `Advance-Tax`. Ignore the "Source code" files, they only contain this page.
2. Unzip it and drag **Advance Tax** into your Applications folder.
3. Open it. Your Mac will block it the first time, because I haven't had the app notarized by Apple. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**. It may ask for your Mac password.
4. Open it again and it comes up in your browser. It looks like a website, but it's running on your own Mac.

That's it. There's nothing else to install.

## What to keep handy

- Your E\*TRADE Gains & Losses export. Pick the **Expanded** version, starting from 1 April 2026.
- Your RSU and ESPP payroll workings. The app tells you which months it needs, so you don't have to dig them all out first.
- Your latest income tax computation from payroll. If you can't find it, your projected taxable income for the year is enough.

Import your sales, add the documents it asks for, and it shows you what to pay and by when.

## A few things to know

- **It's an estimate, not tax advice.** Please check the result before you pay anything.
- **Your documents stay on your Mac**, but the app doesn't encrypt them. Turn on FileVault, and don't use it on a shared account.
- **It works offline.** The one exception is if you ask it to download missing SBI rates, which come from GitHub.
- **Use your personal Mac.** If you decide to run it on a work laptop, following your company's policy is up to you.
- **It's free for personal use**, as is and with no warranty. Please don't pass it on.

This is a personal project. No company makes it or endorses it.

## Updating

Quit the app, then replace the old one in Applications with the new one. Your saved data stays where it is.

## If something goes wrong

Message me with what you were doing and what the app said. Please don't send payslips, tax documents or screenshots that show your figures. A description is enough.
