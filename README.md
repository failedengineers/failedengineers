```bash
$ python manage.py whoami
> failedengineers
```

```python
# profile/models.py

class Developer(models.Model):
    handle      = "failedengineers"
    role        = "Full-stack engineer"
    location    = "Delhi, India"
    stack       = ["Django", "DRF", "Vanilla JS", "HTML/CSS", "Render"]
    philosophy  = "If JS can do it in the browser, the server shouldn't."
    fuel        = "chai"

    def build(self, idea):
        return ship(idea) if idea.is_worth_it else self.build(better(idea))
```

```python
# migrations/

0001_learned_html_and_broke_things.py
0002_discovered_django.py
0003_shipped_HelpMe.py             # therapist booking platform @ Live Life Well India
0004_built_AstroCare.py            # psychometric assessments for students -> LIVE
0005_launched_GymPilot.py          # gym CRM -> LIVE
0006_YoursStory_ByUs.py            # Netflix-style tribute websites, gifts that hit different
0007_slotify_scheduling.py         # slot generator -> on PyPI + LIVE
0008_currently_cooking.py          # <- you are here
```

```python
# urls.py  (everything below is deployed, not localhost)

urlpatterns = [
    path("home/",      "https://ilovelabfile.in/"),
    path("gympilot/",  "https://gympilot.ilovelabfile.in/"),
    path("astrocare/", "https://www.astrocare.livelifewell.in/"),
    path("slotify/",   "https://slotify-scheduling.ilovelabfile.in/"),
    path("pypi/",      "https://pypi.org/project/slotify-scheduling/"),
]
```

```python
# tests.py

def test_does_he_ship():
    assert Developer.projects_live > Developer.projects_planned  # passing

def test_server_load():
    assert heavy_calculation.runs_on == "frontend"  # always
```

<sub>`DEBUG = False` · `ALLOWED_HOSTS = ["*"]` · open to collabs</sub>
