# 03 Career Research Assistant

## Setup
```
# from assignments/week-1/submission (one shared install)
npm install
cp .env.example .env   # add your keys
npm run 03
```

## Endpoint
`POST /career/analyze` on `http://localhost:3000`

```
curl -X POST localhost:3000/career/analyze -H 'Content-Type: application/json' -d '{"targetRole":"Backend Developer","currentSkills":["JavaScript","Node.js"],"experienceLevel":"Fresher","location":"India"}'
```

Success: HTTP 200 `{"response": "..."}`. Invalid input: 400. AI failure/empty answer: 502.

Optional field: `"weeksAvailable": 8` (integer 1-52) adapts the roadmap length.
