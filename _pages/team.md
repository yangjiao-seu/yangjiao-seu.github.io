---
layout: single
title: "Team"
permalink: /team/
author_profile: true
members:
  - name: "Xinci Qiu"
    program: "Incoming Master’s Student"
    research: "A Decentralized Multilevel Approach to Cooperative Multi-Agent Optimization"
  - name: "Yixuan Ding"
    program: "Undergraduate Student"
    research: "Efficient Distributed Trilevel Optimization and Its Theoretical Analysis"
  - name: "Shuai Liang"
    program: "Undergraduate Student"
    research: "Robust Dataset Distillation via Trilevel Optimization"
# Optional fields for each student are website and photo.
---

<style>
.masthead {border-top:3px solid #153954;border-bottom:1px solid #dce4e9}
.masthead__inner-wrap {padding-top:.6rem;padding-bottom:.6rem}
#site-nav .visible-links a {color:#27445b;font-size:.92rem}
#site-nav .masthead__menu-item--lg a {color:#142f48;font:bold 1.22rem/1.35 Georgia,serif}
#site-nav .visible-links a:before {background:#16736f}
#main {color:#263b4c;margin-top:1.65rem}
#main .author__name {font:bold 1.28rem/1.3 Georgia,serif;color:#142f48}
#main .author__bio {color:#465d70;margin-top:.18rem}
#main .author__urls a {color:#145c75}
#main .page__title, #main .page__content h2 {
  font:700 1.54rem/1.2 Georgia,"Times New Roman",serif;
  color:#142f48;letter-spacing:-.018em;clear:both
}
#main .page__title {font-size:1.86rem;margin:0 0 .5rem}
#main .page__content h2 {margin:1.4rem 0 .42rem;border-bottom:1px solid #bcced6;padding:0 0 .28rem;position:relative}
#main .page__content h2:after {content:"";position:absolute;left:0;bottom:-1px;width:2.65rem;height:2px;background:#137675}
#main .page__content p {margin:0 0 .55rem;font-size:.97rem;line-height:1.53}
#main .page__content a {color:#075e75;text-decoration-color:#9dbdc5;text-underline-offset:.14em}
#main .page__content a:hover, #main .page__content a:focus-visible {color:#0d7770;text-decoration:underline}
#main .interests strong {color:#153954}

#main .team-people {list-style:none;margin:0;padding:0}
#main .team-people li {display:flex;align-items:center;gap:1rem;padding:.72rem 0;margin:0;border-bottom:1px solid #e2e9ed}
#main .team-people img {width:4.25rem;height:4.25rem;object-fit:cover;border-radius:50%}
#main .team-people h3 {margin:0;font-size:1.04rem;line-height:1.4}
#main .team-people p, #main .team-note {margin:.12rem 0;color:#536575;font-size:.94rem}
#main .team-people h3 a {text-decoration:none}
#main .team-people h3 a:hover {text-decoration:underline}
#main .student-heading {display:flex;flex-wrap:wrap;gap:.08rem .78rem;align-items:baseline}
#main .student-heading h3 {color:#142f48}
#main .student-heading span {font-size:.84rem;color:#126966;font-weight:500}
#main .team-people .project {font-size:.93rem;line-height:1.45;color:#3d5264;margin:.16rem 0 0}
</style>

<h2 id="faculty">Faculty</h2>
<ul class="team-people">
<li><div><h3><a href="{{ '/' | relative_url }}">Yang Jiao</a></h3>
<p>Assistant Professor, Southeast University</p></div></li>
</ul>

<h2 id="students">Students</h2>
{% if page.members and page.members.size > 0 %}
<ul class="team-people">
{% for member in page.members %}
<li>
{% if member.photo and member.photo != "" %}<img src="{{ member.photo | relative_url | escape }}" alt="" loading="lazy">{% endif %}
<div>
<div class="student-heading">
<h3>{% if member.website and member.website != "" %}<a href="{{ member.website | escape }}">{{ member.name | escape }}</a>{% else %}{{ member.name | escape }}{% endif %}</h3>
{% if member.program %}<span>{{ member.program | escape }}</span>{% endif %}
</div>
{% if member.research %}<p class="project">{{ member.research | escape }}</p>{% endif %}
</div>
</li>
{% endfor %}
</ul>
{% else %}
<p class="team-note">Student profiles will be added soon.</p>
{% endif %}
