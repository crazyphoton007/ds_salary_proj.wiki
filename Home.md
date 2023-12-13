from flask import Flask

app = Flask(__name__)

from . import views  # This imports your routes from views.py
