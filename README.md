# Course-Hoarding-Completion-Illusionist

> Turns 'Purchased' into 'Definitely Learned' (in your head)

## Overview

The Course-Hoarding-Completion-Illusionist is a blockchain-based smart contract system built on the Stacks blockchain using Clarity. This system humorously addresses the common phenomenon of purchasing online courses with good intentions but never actually completing them.

## Smart Contracts

### 1. lecture-2-sticking-point-detector

**Purpose**: Identifies the module where motivation evaporates

This contract monitors course progress and algorithmically detects the exact point where learners typically lose momentum. It tracks:
- Course enrollment timestamps
- Module completion rates
- Average abandonment points
- Motivation decay patterns
- Recovery attempt frequencies

**Key Features**:
- Progress tracking with blockchain immutability
- Statistical analysis of dropout patterns
- Predictive modeling for completion likelihood
- Milestone achievement rewards
- Motivational intervention triggers

### 2. certificate-screenshot-fraud-proofer

**Purpose**: Watermarks 'In Progress' pics with reality

This contract provides authentic verification of course completion status, preventing the common practice of sharing misleading progress screenshots. It ensures:
- Tamper-proof completion verification
- Real-time progress validation
- Authentic certificate generation
- Social media integration safeguards
- Achievement authenticity scoring

**Key Features**:
- Cryptographic proof of completion
- Multi-factor verification system
- Integration with course platforms
- Anti-fraud detection mechanisms
- Transparent achievement ledger

## Installation & Setup

### Prerequisites
- Clarinet CLI installed
- Node.js (v16 or higher)
- Stacks wallet for testing

### Development Setup

1. Clone the repository:
```bash
git clone https://github.com/your-username/Course-Hoarding-Completion-Illusionist.git
cd Course-Hoarding-Completion-Illusionist
```

2. Install dependencies:
```bash
npm install
```

3. Run Clarinet checks:
```bash
clarinet check
```

4. Run tests:
```bash
clarinet test
```

## Contract Functions

### lecture-2-sticking-point-detector

#### Public Functions
- `enroll-student(course-id, student)` - Register student enrollment
- `update-progress(course-id, module-id)` - Update learning progress
- `calculate-motivation-score(student)` - Assess current motivation level
- `predict-completion-likelihood(student, course-id)` - AI-driven completion prediction
- `trigger-intervention(student, intervention-type)` - Activate motivational support

#### Read-only Functions
- `get-student-progress(student, course-id)` - Retrieve current progress
- `get-abandonment-statistics(course-id)` - Course-specific dropout data
- `get-motivation-trend(student)` - Historical motivation analysis

### certificate-screenshot-fraud-proofer

#### Public Functions
- `verify-achievement(student, achievement-data)` - Validate completion claim
- `generate-authentic-certificate(student, course-id)` - Create verified certificate
- `report-fraudulent-claim(reporter, student, evidence)` - Community fraud reporting
- `update-authenticity-score(student, score-modifier)` - Adjust credibility rating

#### Read-only Functions
- `get-authenticity-score(student)` - Retrieve credibility rating
- `verify-certificate-hash(certificate-hash)` - Validate certificate authenticity
- `get-completion-stats(course-id)` - Aggregate completion statistics

## Use Cases

1. **Personal Learning Analytics**: Track your own learning patterns and identify improvement areas
2. **Course Creator Insights**: Understand where students typically struggle
3. **Employer Verification**: Authenticate candidate learning achievements
4. **Learning Community**: Build trust through transparent progress sharing
5. **Gamification**: Reward consistent learning behavior with blockchain incentives

## License

This project is licensed under the MIT License.

---

*Remember: The best course completion strategy is actually starting the course!* 📚✨