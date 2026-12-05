---
# Documentation: https://wowchemy.com/docs/managing-content/

title: "Personalized Coaching via Coachable Health Age and Counterfactual Wearable Trajectories"
event: EMIL Fall'26 Seminars
event_url:
location: Online (Zoom)
address:
  street:
  city:
  region:
  postcode:
  country:
summary: The work introduces Coachable Health Age (CHA), a single age-equivalent score that combines daily steps, sleep duration, resting heart rate and Active Zone Minutes using weighted hazard ratios for cardiometabolic risk, and SensorWM, a sensor world model that forecasts weekly wearable measurements under alternative behavior routines. Trained on nearly 97,000 Fitbit users, SensorWM outperforms a last-value baseline on most forecasts (e.g., R-squared of about 0.88 for resting heart rate and breathing rate), letting users compare the projected health benefit of habits such as sleeping longer or walking more.
abstract: "Personalized health coaching requires moving beyond retrospective wearable summaries toward quantitative, actionable behavioral prescriptions. Here, we introduce Coachable Health Age (CHA), an interpretable health-age metric constructed from modifiable physiological and behavioral signals passively captured by consumer wearables. Across the WEAR-ME (N = 2,780), All of Us (N = 22,748), and longitudinal Fitbit (N = 1,464) cohorts, CHA aligns with established cardiometabolic health and risk scores and it improves prognostic discrimination for incident cardiovascular and metabolic disease beyond age, sex, and body mass index. To enable prospective behavioral optimization, we developed Sensor World Model (SensorWM), an action-conditioned wearable world model pretrained on over 2.2 million person-weeks of longitudinal sensor data from approximately 100,000 participants. SensorWM forecasts multi-week physiological trajectories conditioned on behavioral actions (R-squared = 0.664), outperforming a general-purpose time-series foundation model while preserving clinically relevant information for downstream prediction tasks, including diabetes and hypertension. Finally, we integrate CHA and SensorWM into an agentic counterfactual coaching system to synthesize personalized 12-week coaching plans. In blinded paired reviews, certified lifestyle coaches preferred counterfactual-grounded plans over plans grounded in wearable history alone for overall quality (71.4%, P < 0.001) and anticipated adherence (71.0%, P < 0.001). Board-certified clinicians endorsed safe exercise-intensity limits in 99.2% of ratings of counterfactual-grounded plans and 97.6% of ratings of comparison plans. Automated evaluations across the full cohort also favored counterfactual-grounded plans. These findings establish a framework integrating longitudinal wearable tracking, action-conditioned physiological forecasting, and personalized coaching, supporting prospective evaluation of its effects on behavioral adherence and cardiometabolic health."

# Talk start and end times.
# End time can optionally be hidden by prefixing the line with `#`.
date: 2026-11-18T12:00:00-07:00
date_end: 2026-11-18T12:30:00-07:00
all_day: false

# Schedule page publish date (NOT event date).
publishDate: 2026-12-05T15:20:00-07:00

authors: [saman-khamesian]
tags: []

# Is this a featured event? (true/false)
featured: false

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder. 
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ""
  focal_point: ""
  preview_only: false

# Custom links (optional).
#   Uncomment and edit lines below to show custom links.
# links:
# - name: Follow
#   url: https://twitter.com
#   icon_pack: fab
#   icon: twitter

# Optional filename of your slides within your event's folder or a URL.
url_slides: slides.pdf

url_pdf: https://arxiv.org/abs/2611.08568

# Markdown Slides (optional).
#   Associate this event with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
slides: ""

# Projects (optional).
#   Associate this post with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects = ["internal-project"]` references `content/project/deep-learning/index.md`.
#   Otherwise, set `projects = []`.
projects: []
---
