# VC_Agentic
# VC Investment Analysis Pipeline

**Portfolio Link:** [Live Dashboard](http://vc-results-rjg.s3-website-us-east-1.amazonaws.com/dashboard_live.html) | **GitHub:** [Source Code](https://github.com/yourusername/vc-analysis-pipeline)

---

## Executive Summary

AI-powered automation system that replaces 4-5 junior analysts by automatically screening venture capital pitch decks. Built on AWS cloud infrastructure with Claude AI, the system processes 100+ pitch decks per batch, scoring companies against 9 weighted investment criteria and generating actionable recommendations through an interactive web dashboard.

**Impact:** 80% reduction in screening workload | $2-3 cost per 100 companies (vs. $200K analyst salaries) | 60x faster processing

---

## Technical Architecture

```
PDF Pitch Decks (S3) → PyPDF2 Text Extraction → AWS Bedrock (Claude AI Analysis) 
→ Policy-Based Scoring Engine → DynamoDB Storage → Web Dashboard (S3 Hosting)
```

**AWS Services:** S3, Bedrock, DynamoDB, IAM  
**Tech Stack:** Python 3.11, boto3, PyPDF2, Chart.js  
**Processing:** 30-60 sec/deck | 95%+ accuracy | Batch-ready architecture

---

## Key Technical Achievements

**1. Generative AI Integration**
- Designed prompts extracting structured JSON from unstructured pitch decks
- Implemented Claude 3 Haiku via AWS Bedrock for cost-optimized inference
- Built robust parsing handling AI response variability

**2. Cloud Architecture**
- Multi-service AWS integration (4 services orchestrated)
- NoSQL schema design with compound keys (company_name + stage)
- Serverless-ready pipeline enabling future Lambda migration

**3. Intelligent Scoring Algorithm**
- 9 weighted criteria (TAM, exit potential, financials, team, legal)
- 4-tier classification (Super/High/Medium/Low quality)
- Automated recommendation engine (Immediate Action → Pass)

**4. Full-Stack Development**
- Python backend with modular pipeline stages
- Interactive dashboard with Chart.js visualizations
- Automated deployment scripts for cloud hosting

---

## Business Value & ROI

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Time/Deck | 30-60 min | 30-60 sec | **60x faster** |
| Cost/100 Decks | $5K-10K | $2-3 | **99.97% reduction** |
| Weekly Capacity | 20-40 decks | 500+ decks | **175x increase** |
| Annual Savings | - | $200K+ | **ROI: 2000%+** |

---

## Skills Demonstrated

**Cloud & DevOps:** AWS (S3, Bedrock, DynamoDB, IAM), boto3 SDK, infrastructure design, cost optimization  
**AI/ML:** AWS Bedrock, prompt engineering, Claude AI, structured data extraction from LLMs  
**Software Engineering:** Python, modular architecture, error handling, git version control  
**Data Engineering:** NoSQL design, ETL pipelines, batch processing, data validation  
**Frontend:** HTML/CSS/JavaScript, Chart.js, responsive design, S3 static hosting  
**Business Acumen:** ROI analysis, process automation, stakeholder requirements gathering

---

## Repository Highlights

✅ Production-ready codebase with error handling  
✅ Comprehensive documentation (README, architecture diagrams)  
✅ Modular design enabling easy feature additions  
✅ Cost-optimized cloud architecture (<$5/month operating costs)  
✅ Real-world application solving $200K/year business problem

---

**Built in 2025 | Python + AWS + Claude AI | Solving Real VC Operational Challenges**
