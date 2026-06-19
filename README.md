# Resume Improver Skill

🚀 **AI-powered resume optimizer** for Claude Code — tailors your resume to specific job positions, designed for HR review.

Built with [Agent Skills](https://agentskills.io/) open standard. Works across Claude and other AI platforms.

---

## Features

✨ **Smart Resume Optimization**
- Analyzes job requirements and company context
- Matches your projects to the position
- Generates project outlines tailored to the role
- Suggests improvements with before/after comparisons
- Two-step workflow: suggest → confirm → generate

🎯 **Job-Focused Matching**
- Considers job description, industry trends, company culture
- Prioritizes relevant projects
- Tailors skills section to match requirements
- Optimizes tone for HR review

📋 **Organized Workflow**
- Separate folders for resume, projects, job context
- Clean, scannable output
- Saves optimized resume to file
- Easy to iterate and refine

---

## Installation

### Option 1: Quick Install

```bash
git clone https://github.com/michaelwangyc/resume-improver-skill.git ~/.claude/skills/resume-improver
```

### Option 2: Manual

Copy the entire directory to `~/.claude/skills/resume-improver/`

---

## Quick Start (5 minutes)

### 1. Prepare Your Materials
Place files in the respective folders:

**`Old Resume/`** — Your current resume
- Copy your resume here (e.g., `resume.md` or `resume.txt`)
- Format should follow:
  ```
  姓名｜title
  电话，email，LinkedIn，Website，Github
  
  Objective:
  Education:
  Skills:
  Work Experience:
  Project Experience:
  ```

**`Project/`** — Your project case studies
- Create one file per project (e.g., `payment-sdk.md`, `data-pipeline.md`)
- Use the template in `PROJECT_TEMPLATE.md` for guidance
- Include: overview, your role, tech stack, achievements, impact metrics

**`Job Context/`** — Job & company information
- `job_description.md` — Paste the job posting or write a summary
- `industry_report.md` — (Optional) Industry trends, valued skills, technologies
- `company_report.md` — (Optional) Company mission, culture, tech stack, recent news

**`Optimized Resume/`** — (Output folder)
- Your optimized resume will be saved here after Step 2

### 2. Invoke the Skill
When ready, ask Claude:
```
/resume-improver Senior Software Engineer Stripe
```

Or:
```
/resume-improver Senior Full-stack Engineer
```

Or paste your resume directly and mention the target role.

### 3. Two-Step Process

**Step 1: Analysis & Suggestions** ✓
- I analyze your resume against the job requirements
- I review your projects and suggest the best matches
- I generate project outlines tailored to the role
- I show you 3-5 improvement suggestions
- **You confirm**: "Looks good, generate the optimized resume"

**Step 2: Generate Optimized Resume** ✓
- I create your complete optimized resume
- Save to `Optimized Resume/optimized_resume.md`
- Display in chat for review

---

## File Examples

### Project File Example
See `Project/PROJECT_TEMPLATE.md` for detailed examples

### Job Description Example
See `Job Context/job_description.md` for template

---

## Tips for Best Results

✅ **Do**:
- Be specific about the job title and company
- Include quantified metrics in projects (%, user count, revenue impact)
- Provide industry/company context if available (it really helps!)
- List 3-5 of your strongest projects

❌ **Don't**:
- Leave Project folder empty (I need projects to match against the role)
- Use vague descriptions in projects (specific is powerful)
- Skip the job description (I need to know what they're looking for)

---

## Folder Structure

```
~/.claude/skills/resume-improver/
├── SKILL.md                  # Main skill file (do not edit)
├── README.md                 # This file
├── Old Resume/               # Place your current resume here
│   └── resume.md            # (placeholder)
├── Project/                  # Place your project files here
│   ├── PROJECT_TEMPLATE.md   # Template and examples
│   ├── project1.md           # (your projects)
│   └── project2.md
├── Job Context/              # Place job/company info here
│   ├── job_description.md    # Job posting summary
│   ├── industry_report.md    # Industry trends (optional)
│   └── company_report.md     # Company background (optional)
└── Optimized Resume/         # Output folder (generated)
    └── optimized_resume.md   # Your optimized resume
```

---

## Examples

### Scenario 1: Direct Resume Paste
```
User: I want to optimize my resume for a Senior Engineer role at Google

[Pastes resume directly in chat]

Claude: (Step 1) I read your resume and your 4 projects. 
For Google SRE role, I recommend:
- Reorder your skills: emphasize Go, Kubernetes, systems design
- Highlight your infrastructure projects (DataPipeline, ObservabilityTools)
- Rewrite your objective to show interest in infrastructure/reliability

Ready to generate the optimized resume?

[User confirms]

Claude: (Step 2) [Generates complete optimized resume and saves to Optimized Resume/]
```

### Scenario 2: Using Files
```
User: /resume-improver Staff Engineer at Stripe

Claude: Found your resume in Old Resume/ and 5 projects in Project/
Analyzing for Staff Engineer role at Stripe (payment processing focus)...

[Step 1 suggestions about projects and resume improvements]

User: Looks good, proceed

Claude: [Step 2] [Generates optimized resume]
```

---

## Troubleshooting

**"No resume found"**
- Make sure you've placed a resume file in `Old Resume/` folder
- It should be named something like `resume.md` or `resume.txt`

**"Not enough project information"**
- Add more details to your project files
- Include metrics, achievements, tech stack
- See `PROJECT_TEMPLATE.md` for examples

**"The suggestions don't match the role"**
- Make sure `Job Context/job_description.md` is detailed
- Add `industry_report.md` and `company_report.md` if possible
- More context = better suggestions

---

## Next Steps

1. **Fill in your resume** in `Old Resume/`
2. **Add 3-5 projects** to `Project/` folder (use `PROJECT_TEMPLATE.md` as guide)
3. **Find the job posting** for your target role → paste into `Job Context/job_description.md`
4. **Invoke the skill**: `/resume-improver [Job Title] [Company]`
5. **Review suggestions** → confirm → **get your optimized resume!**

Good luck! You got this. 🚀
