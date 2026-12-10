---
# Documentation: https://wowchemy.com/docs/managing-content/

title: "GlucoAgent: Personalized Glucose Forecasting from Multimodal Personal Context"
event: EMIL Fall'26 Seminars
event_url:
location: Online (Zoom)
address:
  street:
  city:
  region:
  postcode:
  country:

summary: "GlucoAgent is an LLM-based agent that writes and runs Python code over each person's glucose, heart rate, activity, meal, and health profile data to forecast blood sugar 30 to 120 minutes ahead, and it returns a reason and supporting evidence with each forecast."

abstract: "Continuous glucose monitors, smartwatches, meal logs, and health profiles form a rich multimodal personal context that can significantly enhance glucose forecasting. However, existing methods struggle to effectively utilize these signals to improve glucose prediction because the relevance of different modalities varies drastically across individuals and time. We present GlucoAgent, an LLM-based agentic system that addresses this challenge through dynamic, case-by-case analysis at inference time. For each forecast, GlucoAgent writes and runs code over an individual's multimodal context and returns predictions with a reason and supporting evidence. The generated programs are highly diverse, ranging from retrieving similar past meals to fitting and back-testing physiological and statistical models. On CGMacros, a multimodal glucose dataset, GlucoAgent outperforms time series foundation models on every forecasting horizon, achieving an average RMSE of 22.5 mg/dL compared to 23.5 mg/dL of Chronos-2, the leading multimodal time series foundation model. Furthermore, GlucoAgent is highly effective at leveraging multimodal data. The addition of multimodal data reduces its average RMSE by 1.4 mg/dL (24.0 mg/dL to 22.5 mg/dL), compared to a marginal 0.3 mg/dL (23.8 mg/dL to 23.5 mg/dL) improvement for Chronos-2. This advantage is most pronounced in challenging post-meal windows, where GlucoAgent uses multimodal context to reduce 60-minute forecast RMSE by 4.6 mg/dL (31.0 mg/dL to 26.5 mg/dL), far exceeding the 0.8 mg/dL (31.9 mg/dL to 31.1 mg/dL) reduction achieved by Chronos-2."

date: 2026-12-09T12:00:00-07:00
date_end: 2026-12-09T12:50:00-07:00
all_day: false

publishDate: 2026-11-03T12:00:00-07:00

authors: [Pegah Khorasani]
tags: []
featured: false

image:
  caption: ""
  focal_point: ""
  preview_only: false

url_slides: slides.pdf

url_code:
url_pdf: https://arxiv.org/pdf/2611.04126
url_video:

slides: ""
projects: []
---