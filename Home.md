# Ink‑Cal — Always‑On E‑Ink Desk Scheduler
*A desktop appliance that turns any Raspberry Pi into a calendar frame for desk.*

---

## 1 . Project Overview
Ink‑Cal shows your next 24 hours of calendar events on a 2.13″ e‑Paper display.  
A Raspberry Pi periodically fetches events from any CalDAV server (Google‑via‑DAV), renders a monochrome bitmap, and refreshes the panel.  
The goal is to demonstrate **full‑stack embedded development**:

* custom **frame‑buffer driver** (`fb_epd213.ko`) that drives the display over SPI  
* A **daemon** that handles CalDAV, graphics, GPIO button/LED  
* UX (boots straight to the agenda, single‑button refresh)


---
## Diagram

![image](https://github.com/user-attachments/assets/e4d84e36-1bfe-4bf8-be58-bb5701efa81e)


---
## 2 . Target Build System
Yocto

---

## 3 . Hardware Platform
|Component | 
|----|
| Raspberry Pi 4 |
| Waveshare 2.13″ e‑Paper HAT | 
| DS3231 RTC module |


Raspberry Pi 4 loaned by department

---

## 4 . Open‑Source Projects Used

* **libgpiod** – user‑space GPIO handling  
[libgpiod](https://pypi.org/project/gpiod/)
* `python‑caldav` *(Python daemon)* – CalDAV client stack  
[CalDAV](https://github.com/python-caldav/caldav)
* **Pillow** *(Python)* – text rendering
[Pillow](https://pillow.readthedocs.io/en/stable/)

---

## 5 . Previously Discussed Content
* Yocto, Device Drivers

---

## 6 . New Content
| Category | Item |
|----------|------|
| **Topics seen in class but not coded before** | Writing a **fbdev** driver; Device‑Tree overlays |
| **Brand‑new topics** | CalDAV protocol handling, Handling Paper Display, RTC using SPI and I2C|

---

## 7 . Shared Material
No code reused from prior semesters.  

---

## 8 . Source Code Organization
| Repo | URL | Contents |
|------|-----|----------|
| **OS / driver layer** | https://github.com/cu-ecen-aeld/final-project-japa7016 | Device‑Tree overlay, `fb_epd213.ko`, Yocto recipes |
| **Application & docs** | https://github.com/japa7016/ink-cal-application | Application |


---

## 9 . Group Overview
| Team member | Role |
|-------------|------|
| **Jainil Patel** | Kernel driver, Device‑Tree overlay, Yocto integration, GPIO/LED integration documentation |
| **Parth Patel**  | CalDAV client & rendering daemon, RTC integration, documentation |

---

## 10 . Schedule Page
Project timeline and sprint boards:
[Project Schedule](https://github.com/users/japa7016/projects/1/views/1)


---

## 11 . Demo Video
Jainil's Demo Video: [Watch on Google drive](https://drive.google.com/file/d/1ZOY2-S4VnDJuZ_L1tTwsHK8xXMmvs0X_/view)

Parth's Demo Video: [Watch on Google drive](https://drive.google.com/drive/folders/10_9sfAatFzRPZiff8QPlCD6M3pKv_kLJ)



*Prepared by Jainil Patel & Parth Patel — April 2025*
