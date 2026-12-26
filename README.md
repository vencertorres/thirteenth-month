# 13th Month Pay Calculator

A single-page calculator for estimating 13th month pay in the Philippines. It uses plain HTML, CSS and JavaScript, with no framework or build step.

## Usage

Open this link [https://vencertorres.github.io/thirteenth-month/](https://vencertorres.github.io/thirteenth-month/), then choose one of two modes:

- **Monthly basic salary:** enter your salary and select the months worked (1–12, default 12).
- **Total basic salary:** enter the basic salary you actually earned this year. Use this for partial months, unpaid absences or salary changes.

You can also enter other bonuses to see how much exceeds the tax-exempt ceiling. Results update as you type.

## Computation

```
13th month pay = total basic salary earned in the calendar year ÷ 12
taxable excess = max(0, 13th month pay + other bonuses − ₱90,000)
```

Overtime pay and most allowances are not part of basic salary.

## Limitations

- Results are estimates, not payroll or tax advice.
- The calculator assumes a rank-and-file private-sector employee.
- The ₱90,000 ceiling is written into the script, so update it if the law changes.
- The excess shown is the taxable amount, not the tax due.