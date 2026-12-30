# KISSBot

> [!NOTE]
> **No longer maintained.** This project has been archived.

A very simple IRC bot written in Python.

## Overview

KISSBot (Keep It Simple, Stupid) is a lightweight IRC bot with basic automation features, designed to operate in a single IRC channel.

## Features

- Automatically fetches page titles from URLs shared in the channel.
- Can be shut down by typing `die <botname>` in the channel.

## Requirements

- Python
- BeautifulSoup

## Installation

Rename `sample.ini` to `settings.ini` and update the configuration to match your desired IRC server and channel.

Note that the bot only supports one server and one channel.

## Usage

Start the bot from the terminal:

```bash
python bot.py
```

## Planned Features

- Authentication.
- Plugin support.
- Multiple channel support.
- Optional SSL support.
- Optional output and debug mode.
