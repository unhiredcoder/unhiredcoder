<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1200&color=F97316&center=true&vCenter=true&width=620&lines=Hi%2C+I'm+Aditya+Maurya+%F0%9F%91%8B;Full-Stack+Developer+(MERN+%2B+Next.js);I+build+things+that+run+on+their+own+%E2%9A%99%EF%B8%8F" alt="Typing intro" />

<p>
  <a href="https://unhiredcoder.live"><img src="https://img.shields.io/badge/Portfolio-unhiredcoder.live-F97316?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="https://in.linkedin.com/in/aditya-maurya-profile"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <img src="https://komarev.com/ghpvc/?username=unhiredcoder&label=Profile%20views&color=F97316&style=for-the-badge" />
</p>

</div>

### 🧑‍💻 About me
- Full-stack developer from Mumbai, 1+ year shipping production apps with **React, Next.js, Node.js and PostgreSQL**
- I like backend plumbing: job queues (BullMQ, Redis), WebSockets, worker threads and cron automations
- Lately: building small tools that automate boring work end to end, scraping, scheduling and AI-written email included
- Ask me about: Next.js App Router, Prisma, Docker, AWS (EC2, S3, SES)

### 🛠️ Tech stack
<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,nodejs,express,mongodb,postgres,redis,prisma,tailwind,redux,docker,aws,gcp,go,git,githubactions,vercel&perline=10" />
</p>

### 🚀 Featured projects
| Project | What it does | Stack |
|---|---|---|
| **Project One** | One line on the problem it solves | Next.js · Prisma · PostgreSQL |
| **Project Two** | One line on the problem it solves | Node.js · BullMQ · Redis |
| **Project Three** | One line on the problem it solves | React · Socket.IO |

<p align="center"><a href="https://unhiredcoder.live">See all projects →</a></p>

### 📊 GitHub stats
<p align="center">
  <img height="165" src="https://streak-stats.demolab.com?user=unhiredcoder&theme=transparent&hide_border=true&ring=F97316&fire=F97316&currStreakLabel=F97316" />
</p>
<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=unhiredcoder&bg_color=00000000&color=F97316&line=F97316&point=ffffff&hide_border=true&area=true" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/unhiredcoder/unhiredcoder/output/snake.svg" alt="Snake eating my contributions" />
</p>

"Project One/Two/Three" ki jagah apne 3 sabse achhe projects daalo. Har ek ki ek line mein likho ki woh kaunsi problem solve karta hai. Recruiter sabse pehle yahi table dekhte hain.

Sabse cool hissa, snake animation: tumhari contribution graph ko ek saanp khata hua dikhta hai. Iske liye profile repo mein .github/workflows/snake.yml banao aur ye daalo:

name: Snake
on:
  schedule: [{ cron: "0 0 * * *" }]
  workflow_dispatch:
permissions:
  contents: write
jobs:
  snake:
    runs-on: ubuntu-latest
    steps:
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: unhiredcoder
          outputs: dist/snake.svg?color_snake=#F97316&color_dots=#2b2520,#7c2d12,#c2410c,#ea580c,#fb923c
      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
