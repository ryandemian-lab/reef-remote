# Reef remote

The remote version of the reef light app, hosted on GitHub Pages.

It talks to the lights through an MQTT broker (EMQX Serverless), not the home
network. The page holds no passwords: each phone pastes a setup code once,
from the light's app at home (Settings › Remote access › Copy phone setup code).

Built from the reef-controller project with `python3 tools/make_remote.py`.
