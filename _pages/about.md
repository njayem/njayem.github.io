---
title: ""
permalink: /
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<br>

# Hello there, I'm Nadine!

<br>

<!-- Responsive Photo Frame -->
<div class="animate__animated animate__swing" style="text-align: center;">
  <div class="photo-frame">
    <img src="/images/academic-headshot.png" alt="Visual of Parkinson's research pipeline from voice to machine learning model" class="photo-img">
  </div>
</div>

<style>
  .page__content {
    color: #000;
  }
  .photo-frame {
    position: relative;
    display: inline-block;
    width: 90vw;
    max-width: 400px;
    aspect-ratio: 1 / 1;
    border: 12px solid black;
    box-sizing: content-box;
    overflow: visible;
    background: #fff;
  }
  @media (max-width: 768px) {
    .photo-frame {
      width: 85vw !important;
      max-width: 320px !important;
      border-width: 8px !important;
      overflow: hidden !important;
      box-sizing: border-box !important;
    }
    .photo-img {
      width: 100% !important;
      height: 100% !important;
      display: block !important;
    }
  }
  .photo-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }
  .page__content h2 {
    color: #000000 !important;
    margin-top: 2em;
    margin-bottom: 0.8em;
    padding-bottom: 0.35em;
    border-bottom: 1px solid #e6e6e6;
    font-weight: 800;
    letter-spacing: 0.2px;
  }
  .page__content h2:first-of-type {
    margin-top: 2em;
  }
  .page__content h3 {
    display: block;
    font-size: 1.05em;
    font-weight: 900;
    margin-top: 0;
    margin-bottom: 0.8em;
    color: #000000;
    letter-spacing: 0.03em;
  }
  .page__content h3.badge-heading {
    display: inline-block;
    padding: 0.28em 0.65em;
    border-radius: 4px;
    background: #111;
    color: #ffffff;
    border: 1.5px solid #ffffff;
    transition: color 0.2s ease;
  }
  .page__content h3.badge-heading:hover {
    color: #ffffc5;
    cursor: pointer;
  }
  .page__content ul {
    margin-top: 0.6em;
    margin-bottom: 1.2em;
  }
  .page__content ul li {
    margin-bottom: 0.55em;
  }
  .page__content table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.95em;
  }
  .page__content th,
  .page__content td {
    padding: 10px 12px;
    border: 1px solid #e6e6e6 !important;
    vertical-align: top;
  }
  .page__content th {
    background: #f2f2f2;
    font-weight: 700;
  }
  .affiliation-tag {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    margin: 0px 28px;
    text-decoration: none !important;
    transition: transform 0.2s ease;
  }
  .affiliation-tag:hover {
    transform: scale(1.08);
    cursor: pointer;
  }
  .affiliation-logo {
    height: 36px;
    width: auto;
    object-fit: contain;
    display: block;
  }
  .affiliation-marquee {
    overflow: hidden;
    width: 100%;
    padding: 1em 1em 0.6em 1em;
  }
  .affiliation-marquee:hover .affiliation-track { animation-play-state: paused; }
  @keyframes affScroll { 0% { transform: translateX(calc(-1 * var(--set-w, 50%))); } 100% { transform: translateX(0); } }
  .affiliation-track {
    display: inline-flex;
    width: max-content;
    animation: affScroll 24s linear infinite;
    --set-w: 50%;
  }
  .affiliation-set {
    display: inline-flex;
    gap: 48px;
    padding-right: 48px;
  }
  .page__content p {
    line-height: 1.65;
    margin-bottom: 0.8em;
  }
  .research-tag {
    background: #2D5016;
    color: white;
    padding: 6px 16px;
    border-radius: 20px;
    font-size: 0.8em;
    font-weight: 600;
    display: inline-block;
    transition: transform 0.2s ease, background 0.2s ease;
    cursor: default;
  }
  .research-tag:hover {
    transform: translateY(-3px) scale(1.05);
    background: #3a6b1e;
  }
  .research-section-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 16px 14px;
    padding: 6px 4px;
    margin: 0.8em 0 2em 0;
  }
  .page__content a { color: #328de7; }
  .tag-douglas {
    background: #102e70;
    color: white;
    padding: 5px 14px;
    border-radius: 20px;
    font-size: 0.8em;
    font-weight: 800;
    display: inline-block;
  }
  .tag-aplab {
    background: #3f968a;
    color: white;
    padding: 5px 14px;
    border-radius: 20px;
    font-size: 0.8em;
    font-weight: 800;
    display: inline-block;
  }
  .tag-mila {
    background: #63287d;
    color: white;
    padding: 5px 14px;
    border-radius: 20px;
    font-size: 0.8em;
    font-weight: 800;
    display: inline-block;
  }
  .tag-douglas,
  .tag-aplab,
  .tag-mila {
    transition: transform 0.2s ease, box-shadow 0.2s ease;
    cursor: default;
  }
  .tag-douglas:hover,
  .tag-aplab:hover,
  .tag-mila:hover {
    transform: scale(1.12);
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
  }
  .table-btn {
    display: inline-block;
    background: #8a8a8a;
    color: #fff !important;
    font-weight: 700;
    font-size: 0.8em;
    padding: 5px 14px;
    border-radius: 20px;
    text-decoration: none !important;
    transition: background 0.18s ease, transform 0.18s ease;
  }
  .table-btn:hover {
    background: #707070;
    transform: scale(1.06);
    color: #fff !important;
    text-decoration: none !important;
  }
  .page__content table th {
    background: #808080 !important;
    color: #fff !important;
    font-weight: 800 !important;
  }
</style>

## Research Topics

<div>
  <span>AI and Healthcare · Conversational AI · Responsible AI · Human-Computer Interaction</span>
</div>

## Affiliation

<div class="affiliation-marquee" aria-label="Affiliations">
  <div class="affiliation-track" id="affiliation-track">
   <div class="affiliation-set" id="affiliation-set-a">
    <a href="https://www.concordia.ca/" class="affiliation-tag" target="_blank"><img src="/images/affil-concordia.png" alt="Concordia University" class="affiliation-logo"></a>
    <a href="https://mila.quebec/en" class="affiliation-tag" target="_blank"><img src="/images/affil-mila.png" alt="Mila" class="affiliation-logo"></a>
    <a href="https://www.mcgill.ca/" class="affiliation-tag" target="_blank"><img src="/images/affil-mcgill.png" alt="McGill University" class="affiliation-logo"></a>
   </div>
   <div class="affiliation-set" aria-hidden="true">
    <a href="https://www.concordia.ca/" class="affiliation-tag" target="_blank" aria-hidden="true"><img src="/images/affil-concordia.png" alt="Concordia University" class="affiliation-logo"></a>
    <a href="https://mila.quebec/en" class="affiliation-tag" target="_blank" aria-hidden="true"><img src="/images/affil-mila.png" alt="Mila" class="affiliation-logo"></a>
    <a href="https://www.mcgill.ca/" class="affiliation-tag" target="_blank" aria-hidden="true"><img src="/images/affil-mcgill.png" alt="McGill University" class="affiliation-logo"></a>
   </div>
   <div class="affiliation-set" aria-hidden="true">
    <a href="https://www.concordia.ca/" class="affiliation-tag" target="_blank" aria-hidden="true"><img src="/images/affil-concordia.png" alt="Concordia University" class="affiliation-logo"></a>
    <a href="https://mila.quebec/en" class="affiliation-tag" target="_blank" aria-hidden="true"><img src="/images/affil-mila.png" alt="Mila" class="affiliation-logo"></a>
    <a href="https://www.mcgill.ca/" class="affiliation-tag" target="_blank" aria-hidden="true"><img src="/images/affil-mcgill.png" alt="McGill University" class="affiliation-logo"></a>
   </div>
  </div>
</div>

<script>
(function () {
  var track = document.getElementById('affiliation-track');
  var setA = document.getElementById('affiliation-set-a');
  if (!track || !setA) return;
  function updateSetWidth() {
    var w = setA.getBoundingClientRect().width;
    if (w > 0) {
      track.style.setProperty('--set-w', w + 'px');
    }
  }
  updateSetWidth();
  window.addEventListener('load', updateSetWidth);
  var imgs = setA.querySelectorAll('img');
  imgs.forEach(function (img) {
    if (!img.complete) img.addEventListener('load', updateSetWidth);
  });
  if (window.ResizeObserver) {
    new ResizeObserver(updateSetWidth).observe(setA);
  } else {
    window.addEventListener('resize', updateSetWidth);
  }
})();
</script>

<script>
(function() {
  document.addEventListener('DOMContentLoaded', function() {
    var sectionColors = [{ hex: '102e70', color: '#102e70' }, { hex: '3f968a', color: '#3f968a' }, { hex: '63287d', color: '#63287d', driveOverride: '#328de7' }];
    document.querySelectorAll('.page__content span').forEach(function(span) {
      var style = span.getAttribute('style') || '';
      sectionColors.forEach(function(def) {
        if (style.indexOf(def.hex) !== -1) {
          var parent = span.parentElement;
          var next = parent ? parent.nextElementSibling : null;
          if (next && next.tagName === 'P') {
            next.querySelectorAll('a').forEach(function(a) {
              if (def.driveOverride && a.href.indexOf('drive.google.com') !== -1) { a.style.color = def.driveOverride; } else { a.style.color = def.color; }
            });
          }
        }
      });
    });
  });
})();
</script>


## About Me

My academic journey began with a Bachelor of Engineering in Software Engineering from [Concordia University](https://www.concordia.ca/), where I built a solid foundation in problem-solving, critical thinking, and human-centered systems design. I am now an interdisciplinary researcher and Master's student at Concordia University and [Mila](https://mila.quebec/en). In my thesis, [HEARD](/projects/heard/) (Holistic Evaluation and Accountability for Reliable Diagnostics), I ask what it takes for speech AI in Parkinson's disease to earn the trust of those who rely on it, before it is embedded in clinical practice.

My interests have grown well beyond that. I have never been able to look at a technical problem without also seeing its social and ethical dimensions. Technology is not a neutral artifact, and once you understand that, the questions follow naturally. Why does this fail for certain populations? What moral values are embedded in the systems we are building? Who gets to define what responsible deployment actually looks like? That curiosity is what keeps pulling me across so many different disciplines. The work I care about most lives at the intersection of all of them.

<span style="color: #102e70; font-weight: 900; font-size: 1.15em; text-transform: uppercase; letter-spacing: 0.07em; display: block; margin-top: 0; margin-bottom: 0.8em; -webkit-text-stroke: 0.7px #102e70;">The Douglas Research Centre · McGill University · CIUSSS de l'Ouest-de-l'Île-de-Montréal</span>

As a Clinical Data Scientist at the [Douglas Research Centre](https://douglas.research.mcgill.ca/), Canada's second-largest mental health research centre, I build and maintain the data infrastructure of the Voici Speech Bank. I develop pipelines that clean, align and structure longitudinal clinical speech and transcripts across multisite studies, and I manage data collection in REDCap. I also run statistical analyses linking speech features to symptoms and cognition across patient and control cohorts, controlling for demographic and clinical confounds. This infrastructure supports multiple studies on speech, language and discourse in psychosis and relapse prediction.

<div class="research-section-tags">
  <span class="tag-douglas">AI for Psychiatry</span>
  <span class="tag-douglas">Speech Processing</span>
  <span class="tag-douglas">NLP</span>
  <span class="tag-douglas">Clinical Data Management</span>
  <span class="tag-douglas">Data Science</span>
</div>

<span style="color: #3f968a; font-weight: 900; font-size: 1.15em; text-transform: uppercase; letter-spacing: 0.07em; display: block; margin-top: 0; margin-bottom: 0.8em; -webkit-text-stroke: 0.7px #3f968a;">Responsible AI and Governance</span>

In 2022, as an undergraduate at Concordia University, I was awarded an [NSERC USRA](https://www.nserc-crsng.canada.ca/Students-Etudiants/UG-PC/USRA-BRPC_eng.asp), a federal research award, to study surgeons' workflow challenges in ventriculostomy, one of neurosurgery's most error-prone procedures, and to design prototypes that reduce misplacement and improve surgical precision. That project led to a [publication](https://link.springer.com/chapter/10.1007/978-3-031-23223-7_5) at [MICCAI 2022](https://conferences.miccai.org/2022/en/MICCAI2022-WORKSHOPS.html)'s [EPIMI](https://sites.google.com/view/epimi) workshop, and it was there that I discovered I loved research. Since then, my focus has expanded from HCI into responsible AI, governance and ethics, guided by one question: whose values does clinical AI serve? Every system quietly settles trade-offs between competing values, while others live with the result. Using participatory and anticipatory methods, I bring those conflicts to the surface, with the people they affect, before they become embedded in practice. This culminated in [VIRTUES](https://papers.miccai.org/miccai-2026-sat/paper/FAIMI-BRIDGE-EPIMI_029.pdf), a ten-value framework for anticipatory fairness evaluation, built through stakeholder deliberation and design fictions, a strategic foresight method that explores plausible futures before they arrive. Although developed for surgical AI, it is intended to be transferable to any AI system whose decisions affect people's lives. I now hold my own work to the same standard, using VIRTUES as a core tool in my responsible AI practice.

<div class="research-section-tags">
  <span class="tag-aplab">HCI</span>
  <span class="tag-aplab">Responsible AI</span>
  <span class="tag-aplab">AI Governance</span>
  <span class="tag-aplab">Value-Sensitive Design</span>
  <span class="tag-aplab">Algorithmic Accountability</span>
</div>

<!--
<span style="color: #000; font-weight: 900; font-size: 1.15em; text-transform: uppercase; letter-spacing: 0.07em; display: block; margin-top: 0; margin-bottom: 0.8em; -webkit-text-stroke: 0.7px #000;">Emerging Interests</span>

As my work in ethics, governance, and responsible AI has grown, so has my curiosity about the intersection of AI and cybersecurity, particularly around agentic AI systems, resilient infrastructures, and cyber-physical systems. As AI becomes more autonomous and more deeply embedded in critical infrastructure, the questions of how these systems fail, how they are attacked, and how they are made robust feel both urgent and underexplored. This is where I am leaning in next, toward AI safety, and where I hope to contribute. Earlier interests, including participation in the [Climate Change AI Summer School](https://drive.google.com/file/d/13m7Vtn1vXnPvK0c-UG-B_teOFsR2jd6E/view?usp=sharing), shaped how I think about systems-level risk and the societal consequences of technological decisions, a thread that runs through everything I work on today.
-->

## Scholarships, Awards and Honors
<div style="margin-top: 20px;"></div>

<table border="1">
  <tr style="background-color: #000; color: #fff;">
    <th style="color: #fff;">Award</th>
    <th style="color: #fff;">Issuer</th>
    <th style="color: #fff;">Date</th>
    <th style="color: #fff;">Value</th>
    <th style="color: #fff;"></th>
  </tr>
  <tr>
    <td>Power Corporation of Canada Graduate Fellowship</td>
    <td>Concordia University</td>
    <td>Jun 2026</td>
    <td>CAD 5,000</td>
    <td><a href="https://www.concordia.ca/gradstudies/funding/in-program/donor-awards.html" target="_blank" class="table-btn">View</a></td>
  </tr>
  <tr>
    <td>Arbour Foundation Master's Scholarship</td>
    <td>Fondation Arbour</td>
    <td>Sep&nbsp;2025&nbsp;–<br>Sep&nbsp;2027</td>
    <td>CAD 43,000</td>
    <td><a href="https://www.fondationarbour.com/bourses/" target="_blank" class="table-btn">View</a></td>
  </tr>
  <tr>
    <td>FRQNT B1X Award Competition – 92/100, Ranked 9th (Funding Cutoff: 8)</td>
    <td>FRQNT</td>
    <td>Apr 2025</td>
    <td>—</td>
    <td><a href="https://frq.gouv.qc.ca/en/program/frqnt-2024-2025-masters-training-scholarships/" target="_blank" class="table-btn">View</a></td>
  </tr>
  <tr>
    <td>Concordia University Special Entrance Award</td>
    <td>Concordia University</td>
    <td>Jan 2025</td>
    <td>CAD 6,000</td>
    <td><a href="https://www.concordia.ca/gradstudies/funding/external/special-entrance.html" target="_blank" class="table-btn">View</a></td>
  </tr>
  <tr>
    <td>NSERC Canada Graduate Scholarship – Master's (CGS-M)</td>
    <td>Natural Sciences and Engineering Research Council of Canada</td>
    <td>Jan 2025</td>
    <td>CAD 27,000</td>
    <td><a href="https://search.open.canada.ca/grants/record/nserc-crsng%2C110_2024_2025_Q4_137%2Ccurrent" target="_blank" class="table-btn">View</a></td>
  </tr>
  <tr>
    <td>Supplements of the NSERC Undergraduate Student Research Awards – USRA (BPCA)</td>
    <td>FRQNT</td>
    <td>Dec 2022</td>
    <td>CAD 1,500</td>
    <td><a href="https://frq.gouv.qc.ca/en/program/supplements-of-the-nserc-undergraduate-student-research-awards-usra-bpca-2024-2025/" target="_blank" class="table-btn">View</a></td>
  </tr>
  <tr>
    <td>Bourses d'Excellence for Engineering Scholarship</td>
    <td>Quebec Ministry of Education</td>
    <td>Jun 2022</td>
    <td>CAD 3,000</td>
    <td><a href="https://www.quebec.ca/education/etudier-quebec/aide-financiere-etudiants-internationaux/bourses-excellence-gouvernement-quebec" target="_blank" class="table-btn">View</a></td>
  </tr>
  <tr>
    <td>NSERC Undergraduate Student Research Award (USRA)</td>
    <td>Natural Sciences and Engineering Research Council of Canada</td>
    <td>May 2022</td>
    <td>CAD 6,000</td>
    <td><a href="https://search.open.canada.ca/grants/record/nserc-crsng%2C110_2022_2023_Q2_3419%2Ccurrent?amendments" target="_blank" class="table-btn">View</a></td>
  </tr>
</table>


## Leadership, Service and Engagement
<div style="margin-top: 20px;"></div>

<table border="1">
  <tr style="background-color: #000; color: #fff;">
    <th style="color: #fff;">Role</th>
    <th style="color: #fff;">Affiliation</th>
    <th style="color: #fff;">Dates of Service</th>
    <th style="color: #fff;"></th>
  </tr>
  <tr>
    <td>Member</td>
    <td>The International Association for Safe & Ethical AI (IASEAI)</td>
    <td>Sep 2026 –<br>Present</td>
    <td><a href="https://www.iaseai.org/about" target="_blank" class="table-btn">Link</a></td>
  </tr>
  <tr>
    <td>Member</td>
    <td>Arabs in Neuroscience (AiN)</td>
    <td>Apr 2026 –<br>Present</td>
    <td><a href="https://www.arabsinneuro.org/about/" target="_blank" class="table-btn">Link</a></td>
  </tr>
  <tr>
    <td>Member</td>
    <td>The Levantines</td>
    <td>Feb 2026 –<br>Present</td>
    <td><a href="https://levantine-connect--thelevantines.replit.app/" target="_blank" class="table-btn">Link</a></td>
  </tr>
  <tr>
    <td>Member</td>
    <td>Association Étudiante de Mila (AÉM), Mila - Quebec AI Institute</td>
    <td>Oct 2025 –<br>Present</td>
    <td><a href="https://www.concordia.ca/about/administration-governance/board-senate/senate/membership.html" target="_blank" class="table-btn">Link</a></td>
  </tr>
  <tr>
    <td>Subcommittee Member</td>
    <td>Standing Committee on Research, Graduate Students' Association (GSA), Concordia University</td>
    <td>Sep 2025 –<br>Present</td>
    <td><a href="https://www.concordia.ca/about/administration-governance/board-senate/senate/membership.html" target="_blank" class="table-btn">Link</a></td>
  </tr>
  <tr>
    <td>Member</td>
    <td>Arbour Foundation Scholars</td>
    <td>Sep 2025 –<br>Present</td>
    <td><a href="https://www.fondationarbour.com/en/" target="_blank" class="table-btn">Link</a></td>
  </tr>
  <tr>
    <td>Member</td>
    <td>Golden Key International Honour Society</td>
    <td>Sep 2025 –<br>Present</td>
    <td><a href="https://www.goldenkey.org/" target="_blank" class="table-btn">Link</a></td>
  </tr>
  <tr>
    <td>Organizer</td>
    <td>Brainhack MTL, Concordia University x McGill University</td>
    <td>Jul 2025 –<br>Jul 2026</td>
    <td><a href="https://brainhackmtl.github.io/winter2026/" target="_blank" class="table-btn">Link</a></td>
  </tr>
  <tr>
    <td>Subcommittee Member</td>
    <td>Concordia Council on Student Life (CCSL), Graduate Students' Association (GSA), Concordia University</td>
    <td>Jan 2025 –<br>Apr 2025</td>
    <td><a href="https://www.concordia.ca/offices/ccsl.html" target="_blank" class="table-btn">Link</a></td>
  </tr>
  <tr>
    <td>Mentee</td>
    <td>GEMinAI Program, Concordia University's Applied AI Institute</td>
    <td>Oct 2024 –<br>May 2025</td>
    <td><a href="https://www.concordia.ca/research/applied-ai-institute/initiatives/geminai.html" target="_blank" class="table-btn">Link</a></td>
  </tr>
  <tr>
    <td>Ambassador</td>
    <td>School of Graduate Studies, Concordia University</td>
    <td>Sep 2024 –<br>May 2026</td>
    <td><a href="https://api.unibuddy.co/og/concordia-university-postgraduate/buddies/students/66df5f6635b519411372b26b?buddyPosition=share" target="_blank" class="table-btn">Link</a></td>
  </tr>
</table>



<!-- test -->