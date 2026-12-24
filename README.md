# Wireless Research Station

> Public overview of a private project. This repository is documentation only: no source code, no configuration, no recorded data.

A Linux laptop and an Android app that record what nearby radios broadcast. The station rides in my car with its own dashboard screen. I built it to learn how wireless signals behave outside a lab, and how to keep a system running when the power, the network and the USB cables all misbehave.

![How the station works](docs/how-it-works.svg)

## What it does

- Records Wi-Fi beacons, Bluetooth Low Energy advertisements and short radio messages, with time and position.
- Shows the live state of each sensor on a full-screen dashboard. A sensor that stops says so.
- Keeps working with no internet. The laptop writes to a local database first.
- Copies each drive to my home storage over Wi-Fi and checks every file with a SHA-256 hash.
- The Android app records Bluetooth and Wi-Fi on its own and reports to Nexus, my private web platform.

## What it sends

On the laptop, the Wi-Fi capture and the radio receiver only listen. The software-defined radio code can start two receive programs and refuses all others. For Bluetooth, the station also sends standard scan requests, the same question a phone asks when you open its Bluetooth menu, so that devices answer with their names. The Bluetooth listener refuses every command outside a short list, so it cannot pair or write data.

## What was hard

- **USB radios drop off the bus.** The collector waits longer after each failed restart and keeps that wait when the service restarts, because a restart loop also reset the Bluetooth adapter.
- **Missing data looks like quiet air.** Each sensor reports its own health, so "heard nothing" and "not listening" are two different states on the screen.
- **A car cuts the power without warning.** Services stop fast and close the database before the disk goes away.

## Built with

Python, SQLite and systemd on Kali Linux. Kismet for Wi-Fi, rtl_433 for radio, gpsd for position. Kotlin and Jetpack Compose on Android. An automated test suite covers the station's code.

## Privacy

No recordings, locations, network names or device addresses are published here.
