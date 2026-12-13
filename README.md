# NileGrid Cyber - ISC2 CC Bootcamp Portal

This website serves as the official training portal for participants enrolled in the **NileGrid Cyber Cybersecurity Training Program**.

The program features a **5-Day Intensive Certified in Cybersecurity (CC) Certification Bootcamp**, combining comprehensive theoretical instruction with hands-on practical sessions covering commonly used cybersecurity tools. The portal is structured around the five ISC2 CC examination domains and provides participants with lecture materials, practical exercises, assessments, study resources, flash cards, and interactive domain games.

## About the Bootcamp

The 5-Day Intensive CC Certification Bootcamp prepares participants for the ISC2 Certified in Cybersecurity (CC) certification. The training covers the complete ISC2 CC examination outline through instructor-led sessions, guided laboratories, practice assessments, and exam-focused revision activities.

The bootcamp was designed for beginners and early-career technology or cybersecurity learners. It combines foundational theory with supervised practical work using tools for cybersecurity analysis, networking, vulnerability assessment, forensics, incident response, and security operations.

## Portal Features

- Five-day, domain-based bootcamp program
- Downloadable and viewable lecture slides
- Pre-assessment, post-assessment, and mock examinations
- ISC2-aligned study guide
- Interactive games for all five CC domains
- Domain-specific flash cards
- Quick-review flash card deck
- Bootcamp program and official poster downloads
- Responsive dark and light presentation
- Mobile-friendly student navigation

## ISC2 CC Domains

1. Security Principles
2. Security Governance
3. IAM Concepts
4. Networking and Cloud
5. Security Operations and Incident Response

## Repository Structure

```text
cc-bootcamp-app/
|-- index.html
|-- README.md
|-- assessments/
|   |-- CC_Certification_Mock_Exam_35Questions.html
|   |-- CC_Intensive_Bootcamp_Post_Assessment_Exam_A.html
|   |-- CC_Intensive_Bootcamp_Post_Assessment_Exam_B.html
|   |-- CC_Intensive_Bootcamp_Post_Assessment_Questions.html
|   `-- CC_Intensive_Bootcamp_Pre_Assessment_Questions.html
|-- flash-card-games/
|   |-- cc_domain_games.html
|   |-- domain1_flash_cards.html
|   |-- domain2_flash_cards.html
|   |-- domain3_flash_cards.html
|   |-- domain4_flash_cards.html
|   `-- domain5_flash_cards.html
|-- resources/
|   |-- bootcamp-program.pdf
|   |-- CC_StudyGuide.pdf
|   `-- ngc_boot_poster_v1.png
`-- slides/
    |-- Day1_SecurityPrinciples.pptx
    |-- Day2_SecurityGovernance.pptx
    |-- Day3_IAM.pptx
    |-- Day4_Network_Cloud.pptx
    `-- Day5_SecOps_IR.pptx
```

## Getting Started

### Open the Portal

Because the application uses relative file paths, open `index.html` directly in a modern browser:

```text
index.html
```

For local development, you can also serve the project directory with any static web server. For example, using Python:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000/` in your browser.

## Available Resources

- [Bootcamp Program](resources/bootcamp-program.pdf)
- [ISC2 CC Study Guide](resources/CC_StudyGuide.pdf)
- [Bootcamp Poster](resources/ngc_boot_poster_v1.png)
- [Interactive Domain Games](flash-card-games/cc_domain_games.html)
- [35-Question CC Mock Exam](assessments/CC_Certification_Mock_Exam_35Questions.html)

## Technology

The portal is implemented as a lightweight static website using:

- HTML5
- Tailwind CSS
- Alpine.js
- Vanilla HTML and JavaScript assessments and games

An internet connection is required for the Tailwind CSS and Alpine.js CDNs when those libraries are not cached locally.

## Assessment Targets

The ISC2 CC exam uses a scaled score system. The portal's training activities include practice questions and timed mock examinations to help participants measure readiness, identify knowledge gaps, and revise weak areas before the official exam.

## Instructor

**Mr. Macuei Mathiang Ring, MSc**

For coordinator inquiries: **Mr. Angok Dhurbeny - 0928-055-190**

## Important Notice

This portal is an educational training aid and is not an official ISC2 publication. All exam objectives and certification requirements should be verified through official ISC2 resources.
