<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=190&section=header&text=Witchaya%20Dithiphan&fontSize=42&fontColor=ffffff&fontAlignY=36&desc=Poom%20%C2%B7%20Computer%20Engineering%20%40%20KMITL&descAlignY=58" alt="Witchaya Dithiphan, Computer Engineering at KMITL" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=2F81F7&center=true&vCenter=true&width=600&lines=Aspiring+Data+Engineer;Building+pipelines+that+survive+failures;Looking+for+a+Data+Engineering+internship" alt="Aspiring Data Engineer, looking for an internship" />

</div>

## About me

I am a Computer Engineering student at KMITL, Thailand, moving into **Data Engineering**. What I enjoy most right now is making data arrive correctly, and working out what happens when a step fails halfway.

- Looking for a Data Engineering **internship or co-op**
- Recently added a BigQuery data mart and a dashboard to my pipeline
- Still practising data warehousing and data modelling; dbt is next

## Featured project

### [BTC Trading Data Platform](https://github.com/Witchaya-Dithiphan/btc-trading-data-platform)

An hourly data pipeline for Bitcoin price data: Apache Airflow and PostgreSQL in Docker, a star schema data mart in BigQuery with automatic checks, and a dashboard. A separate executor turns its signals into orders on a demo account.

```mermaid
flowchart LR
    MT5[MetaTrader 5] --> R[(raw)] --> C[(clean)] --> Q{quality} --> F[(features)] --> S[(signals)] --> E[executor] --> MT5
    S --> BQ[(BigQuery mart)] --> D[dashboard]
```

Idempotent loads · raw layer · quality checks that stop the run · star schema · mart checks · crash recovery · tests and CI

## Other work

| Project | What it is | Type |
|---|---|---|
| [QQQ Volatility Forecasting](https://github.com/Witchaya-Dithiphan/QQQ-Volatility-Forecasting) | Forecasting 5-day volatility, with 19 models written in NumPy and a test set used once | Team, Machine Learning course |
| [PlayCast](https://github.com/Witchaya-Dithiphan/Playcast) | Predicting how many people will own a new Steam game | Linear Algebra course |
| [URFT](https://github.com/Witchaya-Dithiphan/Socket-Programming) | Reliable file transfer built on UDP, using Selective Repeat | Computer Networks course |
| [TicketLemon](https://github.com/Witchaya-Dithiphan/TicketLemon) | Event ticketing web app in pure Python | Team, OOP course |

## Tools

**What I work with now**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**Used before in courses and small projects**

![C](https://img.shields.io/badge/C-555555?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++_(Arduino)-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)

## Contact

[![Email](https://img.shields.io/badge/Email-poom.witchaya%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:poom.witchaya@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-poom__wd-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/poom_wd/)
![Facebook](https://img.shields.io/badge/Facebook-Witchaya_Dithiphan-1877F2?style=for-the-badge&logo=facebook&logoColor=white)
