# Kamron Mamajonov

**Software developer · Gas metering & industrial data**

Andijan Region, Uzbekistan

I work in technical operations at a gas distribution station, and I build the software my own team needs — Windows desktop tools, Android apps, web systems and automation bots that field operators and engineers use every day.

Most of what I build starts the same way: data sits locked inside a measurement device, a spreadsheet or a paper form, and someone is copying it by hand. I write the tool that stops that.

Currently focused on **C# and .NET desktop development**.

---

## What I work with

- **Languages** — C#, Kotlin, Python, JavaScript, SQL
- **Desktop** — .NET, Windows applications, WinUI 3 / XAML, MVVM
- **Mobile** — Android (Kotlin, Room, AlarmManager, Firebase Cloud Messaging)
- **Web** — HTML, CSS, JavaScript, React, Node.js
- **Data** — Excel/XLSX parsing and generation, PDF report generation, print layout
- **Domain** — gas metering equipment (AutoPilot PRO, FloBoss-107, Emcos3), metrological documentation

---

## Projects

### GazArxiv A4 — Windows desktop

Reads the `.xls` / `.xlsx` measurement archives exported by **AutoPilot PRO** and **FloBoss-107** gas metering devices and turns them into A4 print-ready reports with calculated totals. The two device families export completely different archive layouts, so each gets its own parser. Replaced a formatting job that used to be done by hand every month.

### Gas Notification Layer (Emcos3) — Android

A notification layer built on top of the Emcos3 gas metering platform. Push alerts for diaphragm parameter changes, GOST status changes, pressure-differential thresholds and low-battery events on remote metering equipment. Firebase Cloud Messaging with a polling backend.

### GTS Technical Passport Registry — Web

Web-based registry for the technical passports of gas distribution stations. Replaced paper records with structured, searchable data for the engineering service.

### Network Status Reporting Bot — Python / Telegram

Used by Andijon GTS operators to report network shut-off and restoration events straight from the field. Generates Excel reports for management automatically. Deployed with persistent volume-backed storage.

### Navbatchilik — Android / Kotlin

Duty-scheduling app with Room database persistence, exact alarms via AlarmManager, and alarm restoration after device reboot.

### Inspection Act Generator — Web

Parses an Excel equipment database, renders a formal two-page inspection act and exports it to PDF, with pagination tuned for correct A4 printing.

---

## Currently learning

- Microsoft's Foundational C# certification path
- Building a WinUI 3 desktop app in C# — applying MVVM, XAML data binding and async patterns already familiar to me from Kotlin and Android

---

## Reach me

kamron4404507@gmail.com
