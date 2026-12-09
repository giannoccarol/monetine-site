---
layout: default
title: "Monetine Privacy Policy"
lang: en
---

# Monetine Privacy Policy

Last updated: 9 December 2026

Monetine is an Android app for keeping track of spending, income and net worth. It is developed by Lorenzo Giannoccaro ("we"). This page explains which data the app uses, where it goes and how you control it.

## In short

- Your data stays on your phone. Monetine does not ask you to create an account, and your transactions, accounts and balances are never sent to us.
- There are no ads, no analytics and no tracking tools of ours. If you choose Gemini Nano on your phone, Google ML Kit, which runs it, sends Google technical diagnostics (never your texts, photos or replies).
- If you connect an artificial intelligence (AI) provider, Monetine sends it the text you dictate or type, the photos you attach and a summary of your finances, only when you use an AI feature. You choose the provider and use your own key.
- On supported phones you can instead use Gemini Nano, a model that runs on the phone: what you dictate, type or photograph is not sent anywhere to be processed.
- If you report an AI reply, we receive only that reply, the reason you pick and your note.
- Speech recognition is Android's system service.
- If Android backup is on, a copy of the data goes to your Google account.

## What stays on your phone

Everything you enter is stored only in the app's storage on your phone:

- transactions (amount, date, title, category, merchant, notes, account);
- accounts with their monthly balances, categories, recurring transactions, loans and past imports;
- app settings (theme, reminder, chosen provider and model, custom endpoint address, amount to set aside);
- your AI provider keys, encrypted with an Android system key (Android Keystore) that cannot leave the phone.

We have no access to any of this data.

## What goes to the AI provider, and when

AI features are optional. Until you set up a provider in Settings → "AI provider and API key", Monetine sends nothing to anyone, and with the "Use AI" switch off it never does. You can always enter and browse your data by hand.

Before the first data reaches a provider, Monetine shows which provider, model and address will receive it and what is sent, and asks for your consent. Without it nothing is sent. You can withdraw it on the provider's page in the settings ("Withdraw"); it is asked again if you change the address of a custom endpoint, or if what the app sends changes.

You pick the provider from the list (for example Anthropic, OpenAI, Google Gemini, Mistral or OpenRouter) or enter your own endpoint, such as a model running on your computer. Monetine connects directly to the provider with your key: the data does not pass through us.

**Chat and dictation.** When you send a message to the assistant, typed or dictated, Monetine sends:

- your message and the earlier messages of the same conversation, including the assistant's proposals;
- a summary of your data, needed to answer: the phone's country, the app language, the currency and today's date, categories, accounts with bank and latest balance, the last 40 transactions (date, amount, title, category, merchant, account), totals per category for the last six months, recurring expenses, how much you can still spend this month, prices of repeat purchases over the last year, meal vouchers (balance, value and expiry date of the vouchers, monthly use and top-up), and loans (name, lender, amounts, rates, instalments).

**Photos.** In the chat you can attach photos, such as receipts or payment screenshots, up to four per message, from the camera or the gallery. Monetine sends them with that message only, and does not send them again later in the conversation. Before sending a photo, the app:

- shrinks it so that its longest side is at most 1,600 pixels;
- saves it again as JPEG, removing all metadata: location, date taken, phone model and any other EXIF data.

The picture itself is sent as it is: if the receipt shows a name, a tax code or the last digits of a card, the provider sees them too. To leave them out, crop or cover them before attaching the photo.

Monetine does not keep your photos. A photo stays in the phone's memory while the conversation is open and is gone when you confirm, start a new conversation or Android closes the app. A photo taken with the camera is deleted from the app's storage as soon as it has been read. What the AI reads becomes the proposed transaction: merchant, date, total and, in the note, the lines of the receipt.

The provider test in the settings sends only a sample sentence and the list of default categories, never your data.

**Analysis in Statistics.** Only when you ask for it, Monetine sends monthly income and expense totals, totals per category month by month, recurring expenses, prices of repeat purchases and the list of categories.

**Importing a bank statement.** If a provider is set up:

- for the rows the app's own rules cannot classify, it sends the description (up to 140 characters), counterparty (up to 80), amount, type and the category written in the file (up to 60), to get a suggested category and title;
- if the app does not recognise the file's columns, it sends the first 20 rows (each cell cut to 40 characters) so the model can work out the layout.

Before sending them, Monetine hides IBANs, card numbers and Italian tax codes. In the rows the bank puts above the table, it also hides the values next to each label, such as account holder and account number. A name written on its own, without a label, could still be sent.

**Technical data.** As with any internet connection, the provider sees your phone's IP address. Monetine identifies itself as "Monetine/version (Android)". With OpenRouter it also sends the app's name and the address of its website; with OpenCode, a random code for each conversation.

**What the provider does with it.** Retention, use and location of the data depend on the terms of the provider you chose, with whom you have a direct relationship. Some providers, especially on free plans, may keep messages or use them to improve their models. Some are based outside the European Union, for example in the United States or China. Read the provider's privacy policy before connecting it. With a local model, the data stays on your network.

**Encryption.** Monetine sends data only over encrypted connections (HTTPS). The only exception is a custom endpoint on your local network, such as a model running on your computer: for local addresses (localhost, 127.x.x.x, 192.168.x.x, 10.x.x.x, 172.16–31.x.x, 169.254.x.x, .local names, and the IPv6 addresses ::1 and fc00::/7) the app also accepts `http://`, which is not encrypted but stays on your local network. Any other address must use `https://`.

**AI-generated content.** The assistant's replies and proposals are generated by an AI model and may contain mistakes. No operation proposed by the assistant is saved without your confirmation, unless you turn off confirmation in the settings; deleting accounts and transactions always asks for confirmation.

## Gemini Nano on your phone

On some recent phones (for example Pixel 9 or later, Galaxy S25 or later and some Xiaomi, OnePlus and OPPO models) you can choose "Gemini Nano" as the AI, in Settings or in the guide on first launch. Gemini Nano is a Google model that runs on the phone through Android's AICore service. With it, Monetine records expenses and income, also from receipt photos; questions about your data, charts, AI tips and imports with AI need a provider with a key.

- **What is processed, and where.** The text you dictate or type, the photos you attach, today's date, the currency, the phone's country and your categories are processed by the model on the phone. Nothing is sent to an AI provider or to us, so Monetine does not ask for the consent described above.
- **The model.** Android downloads it from Google the first time, through AICore, and keeps it up to date; Monetine only asks Android to download it.
- **Google ML Kit diagnostics.** Monetine talks to the model through Google ML Kit, a Google library. ML Kit sends Google diagnostic and usage data: device information (maker, model, Android version), app information (package name and version), an identifier for each installation that is not meant to identify you or the phone, performance figures such as response times, the size of requests and replies, the languages configured, error codes and event types (for example, start-up and model download). According to Google it does not include the content of your messages, photos or replies, it travels over encrypted connections and is not passed to third parties. Google describes this data at https://developers.google.com/ml-kit/android-data-disclosure. We do not receive it.
- **When.** ML Kit does not start when you open Monetine. It starts when you open the choice of AI, in the first-launch guide ("Connect the AI") or in Settings ("AI provider and API key"), because Monetine asks Android whether your phone supports Gemini Nano so it can show it first; and while you use Gemini Nano. So it can send these diagnostics even if you then pick another provider. If you enter your expenses by hand and never open that choice, ML Kit sends nothing.

## Reporting an AI reply

If a reply or a tip from the AI is offensive, wrong or risky, you can report it without leaving the app: long-press the reply in the chat and choose "Report reply", or tap "Report" on the AI tips in Statistics. The report sheet says what will be sent, and nothing leaves the phone until you tap "Send".

A report contains only:

- the reported text as you see it, up to 8,000 characters. It may include figures from your data that the AI quoted, such as amounts, shops or account names;
- the reason you chose: offensive, wrong, risky advice or other;
- your note, if you write one, up to 1,000 characters.

It contains no AI key, accounts, transactions, provider, model or phone identifiers. Reports reach a small service of ours that runs on Cloudflare (Cloudflare, Inc., which hosts it for us) and are kept there for 365 days, then deleted automatically. Our service does not store your IP address; Cloudflare handles it to deliver the request, under its own privacy policy. We use reports only to find and fix wrong or inappropriate AI replies. To have a report deleted earlier, write to lorenzo.giannoccaro998@gmail.com saying roughly when you sent it and what it said.

## Speech recognition

To dictate, Monetine uses Android's system speech recognition service, the one set on your phone (usually Google's). Monetine asks for microphone permission but does not record or store audio: it only receives the recognised text. Depending on the phone and its settings, the system service may process your voice on the phone or on its provider's servers, under that provider's terms.

## Backup

**Android automatic backup.** Monetine allows Android backup. If it is on, Android copies the app's data (the database with transactions, accounts and balances, and the settings) to your Google account on Google Drive, and restores it on a new phone when you transfer your data. AI provider keys are excluded. The backup is run by Google under its terms and we have no access to it. You can turn it off in Android's backup settings.

**Manual backup and export.** In the app's import and export section you can create a full backup (a JSON file with all your data, without AI keys) or a CSV file of your transactions. You save them wherever you choose. The files are not encrypted: keep them safe. Restoring a backup replaces all current data.

## Widgets, notifications and sharing

- Home screen widgets show amounts, balances, titles and categories of transactions, visible to anyone who looks at your phone. With the option to hide amounts in widgets, amounts become "•••"; charts, percentages and titles remain.
- The evening reminder is off until you turn it on, and it shows no amounts.
- "Share" on the personal inflation card opens Android's share menu with a short text of percentages and prices. It only happens when you tap it, towards the app you pick.

## Permissions

- **Microphone:** to dictate. Asked the first time you tap the microphone.
- **Camera and photos:** no permission. Photos are chosen with Android's photo picker, which gives the app only the photos you pick; to take a photo, Monetine opens your camera app.
- **Notifications:** only for the evening reminder, when you turn it on.
- **Internet:** only to reach the AI provider you set up, to send the reports you choose to send and, if you use Gemini Nano, for Google ML Kit's diagnostics and the model download.
- **Network state and AICore:** added by Google ML Kit, used only with Gemini Nano: to know whether the phone is online and to reach the model on the phone.
- **Nearby devices** (Android 17 and later): only if you connect Monetine to an AI server on your own network, such as Ollama on your computer. Android asks for it before the first connection; it is not used for anything else.
- **Run at startup and vibration:** to reschedule the reminder after a restart, and for haptic feedback.

## How long data is kept, and how to delete it

Data stays on your phone until you delete it. You can delete single transactions, accounts and loans, undo an import, or erase everything by uninstalling the app or with "Clear storage" in Android settings. The Google Drive backup follows Android backup rules. For data already sent to an AI provider, contact the provider; for Google ML Kit diagnostics, Google's privacy policy applies. Reports of AI replies are kept for 365 days on our service, then deleted; you can ask us to delete one earlier.

## Your rights

The EU General Data Protection Regulation (GDPR) gives you the right to access, correct and erase your data, to restrict or object to its processing, and to receive it in a machine-readable format (portability). Apart from the AI replies you report, we do not hold your data, so you exercise most of these rights directly in the app: you can view, edit, export and delete everything. For data sent to an AI provider, write to the provider; for Google ML Kit diagnostics, to Google; for a report you sent us, write to us.

For any question about this policy, write to lorenzo.giannoccaro998@gmail.com. If you live in the EU, you can also lodge a complaint with your data protection authority; in Italy, the Garante per la protezione dei dati personali (www.garanteprivacy.it).

## Children

Monetine is intended for adults.

## Changes

If the app changes how it uses data, we will update this page and the date at the top. Important changes will also be announced in the app.

## Contact

Lorenzo Giannoccaro — lorenzo.giannoccaro998@gmail.com
