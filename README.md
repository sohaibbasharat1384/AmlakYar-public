# AmlakYar — Real Estate

[فارسی](README.fa.md)

> **This is a public showcase.** The source code is private and is not included in this repository.

A smart property-listing platform for real-estate agencies: supply and demand listings, a property–applicant matching engine, subscriptions and online payment; a Flutter app for Windows, web and Android on a Django backend.

**Portfolio page:** https://sohaibbasharat.pro/en/projects/amlak-yar/

## Overview

AmlakYar is a smart platform for recording, managing and matching property listings, designed for real-estate agencies and their agents. Its main edition is a Windows desktop app built with Flutter, with web and Android editions too, on a Django backend.

The main modules are users, agencies and agents, subscriptions and payment, supply and demand listings, property–applicant matching, notifications and reports. The matching engine combines database filters with weighted scoring in Python to find and rank the best properties for each applicant.

The backend is Django with Django Ninja and OpenAPI docs; data is validated with Pydantic, sign-in uses SMS one-time codes and JWT tokens, and Redis handles caching, login codes, rate limiting and the Celery queue. Agency subscriptions are paid through Zarinpal, and all dates are Jalali.

The UI is built with Flutter and Material 3, fully Persian and right-to-left with light and dark themes. State is managed with Riverpod, tokens refresh automatically and are kept in secure storage, reports have charts, and every property card can be printed or shared as a PDF.

## Features

- Supply and demand listing management
- Property–applicant matching with weighted scoring
- Agency and agent management
- Subscriptions and online payment via Zarinpal
- SMS one-time-code sign-in
- Management reports and charts
- Property cards printed or shared as PDF
- Flutter app for Windows, web and Android with light and dark themes

## Tech stack

Flutter, Dart, Riverpod, Material 3, Python, Django, Django Ninja, Pydantic, JWT, PostgreSQL, Redis, Celery, Zarinpal, RTL UI

## My role

Full-stack design & development

_The source code of this project is private._

## Screenshots

![Dashboard of the AmlakYar real-estate platform built by Sohaib Basharat](screenshots/01.webp)
*Dashboard of the AmlakYar real-estate platform built by Sohaib Basharat*

![Property listing and advanced search in the AmlakYar platform](screenshots/02.webp)
*Property listing and advanced search in the AmlakYar platform*

![Reports and management charts in the AmlakYar platform](screenshots/03.webp)
*Reports and management charts in the AmlakYar platform*

---

Built by **Sohaib Basharat** · [sohaibbasharat.pro](https://sohaibbasharat.pro/en/)
