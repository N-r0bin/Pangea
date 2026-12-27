# Pangea: Multilingual Web Chat

A web chat where people can read the conversation in their own language. Built in 2022 as the team project for COMP202 Software Engineering, with Noha Ali as team leader.

## Features

- One-to-one chat over WebSockets, so messages arrive without reloading the page
- Accounts and login using Django's built-in authentication
- Conversations and messages saved in a database
- Page translation into 11 languages with the Google Translate website widget

## Technologies

Python, Django, Django Channels (WebSockets), SQLite, JavaScript with jQuery, Bootstrap

## Project structure

| Path | What it does |
|---|---|
| `chat/consumers.py` | Receives messages over WebSockets, saves them and sends them on |
| `chat/models.py` | Conversations and messages |
| `chat/templates/`, `static/` | The chat page |
| `Pangea/` | Project settings and routing |

## Running it locally

Written for Python 3.10.

```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Add users and conversations (threads) at `/admin/`, then open `/chat/`.

## Notes

- This is a student project, not meant for real use as it is.
- The chat interface is based on a YouTube tutorial.
