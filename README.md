# NTU FGO Optimizer

A single-file browser app for tracking NTU course grades, calculating the original CGPA, and recommending the best S/U combination within Flexible Grading Option quotas.

## How to Use

1. Double-click `index.html` to open it in a browser.
2. Add each course's code, type, AU, and grade under the relevant semester.
3. Adjust the available AU for Pool A and Pool B as needed.
4. Review the S/U recommendations and optimized CGPA.

Data is saved automatically in the current browser's `localStorage`. No server is required.

## Features

- Finds the best S/U combination within Pool A and Pool B quotas.
- Add, edit, and delete courses.
- Add, rename, exclude, and delete semesters.
- Adjust Pool A / Pool B quotas and view usage progress.
- Undo recent changes.
- Import and export planning data as JSON.
- Load sample data with one click.
- View semester stats, course stats, remaining quotas, and recommendations.
- Migrates saved browser data from the older version automatically.
- Optimized desktop and mobile layouts.

## Course Type Rules

- Pool A: `Major`, `ICC`, `MPE`
- Pool B: `BDE`

Grade points use the built-in mapping below:

| Grade | Point |
| --- | ---: |
| A+ / A | 5.0 |
| A- | 4.5 |
| B+ | 4.0 |
| B | 3.5 |
| B- | 3.0 |
| C+ | 2.5 |
| C | 2.0 |
| D+ | 1.5 |
| D | 1.0 |
| F | 0.0 |

## Import Format

Import files should be JSON. The core structure is:

```json
{
  "poolAQuota": 12,
  "poolBQuota": 12,
  "semesters": [
    {
      "name": "Year 1 Sem 1",
      "isExcluded": false,
      "courses": [
        { "code": "SC1003", "type": "Major", "au": 3, "grade": "B+" }
      ]
    }
  ]
}
```

The `id` field can be omitted. The page will generate IDs automatically.
