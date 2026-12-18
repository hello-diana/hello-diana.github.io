---
title: 'Do As I Do, Not As I Say: On-Policy Distillation Inherits the Teacher in Vision-Language Models'
authors:
  - Frank F. Yang
  - Kefei Yan
  - Yiren Wang
  - admin
# Use the conference year for citations and the preprint date for site visibility.
date: '2027-01-01'
hide_date: true
publishDate: '2026-10-14'
publication_types: ['paper-conference']
publication: 'International Conference on Learning Representations (ICLR 2027)'
publication_short: 'ICLR 2027'
doi: '10.48550/arXiv.2610.20989'
summary: 'A study of how teacher reliability shapes the accuracy and completion behavior learned through on-policy distillation in vision-language models.'
tags:
  - Vision-Language Models
  - Knowledge Distillation
  - Model Reliability
featured: true
weight: 80
url_pdf: 'https://arxiv.org/abs/2610.20989'
url_code: 'https://github.com/ffy208/opd-inherits-teacher-vlm'
image:
  caption: 'Figure 1 from the paper: accuracy, completion, and rollout termination under on-policy distillation and supervised fine-tuning.'
  focal_point: 'Smart'
  preview_only: false
  alt_text: 'Four plots comparing SFT and on-policy distillation: ChartQA and Geometry3K accuracy, Geometry3K completion rates, and rollout termination during OPD from base and SFT students.'
---

This work compares **on-policy distillation** with filtered supervised fine-tuning in vision-language models. It examines how teacher supervision on student-generated trajectories affects both answer accuracy and the ability to complete a response.

The results show that on-policy supervision can transfer persistent teacher failure modes as well as knowledge, making teacher reliability on student-visited states central to successful distillation.
