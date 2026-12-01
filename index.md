---
title: MindTabs privacy
description: Privacy policies for MindTabs, a browser extension for Microsoft Edge and Google Chrome that keeps everything it records on your device.
---

# MindTabs privacy

MindTabs is a browser extension for Microsoft Edge and Google Chrome. It shows which of your browsing habits research links to focus (ADHD), sleep and mood, and points you to validated self-checks and real help. It is not a diagnosis.

Everything MindTabs records stays in your browser, on your device. It has no server, sends nothing anywhere and records nothing until you agree.

{% assign edge_page = site.pages | where: "url", "/edge/" | first -%}
{% assign chrome_page = site.pages | where: "url", "/chrome/" | first -%}
{% if edge_page or chrome_page -%}
## Privacy policies

{% if edge_page %}- [Privacy policy for Microsoft Edge]({{ '/edge/' | relative_url }})
{% endif %}{% if chrome_page %}- [Privacy policy for Google Chrome]({{ '/chrome/' | relative_url }})
{% endif %}
{%- else -%}
The privacy policies for Microsoft Edge and Google Chrome will be published on this site.
{%- endif %}
