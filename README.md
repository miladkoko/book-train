# Book Train

مخزن شخصی برای نگهداری جزوه‌ها و دوره‌های آموزشی به‌صورت ساختاریافته.

## ساختار مخزن

هر دوره در یک پوشه مستقل زیر `courses/` قرار می‌گیرد تا با دوره‌های دیگر تداخل نداشته باشد.

```text
courses/
  financial-mathematics/
    README.md
    syllabus.md
    lessons/
      01-linear-algebra-calculus/
        01-vectors-and-matrices.md
  finance-fpa/
    README.md
    syllabus.md
    lessons/
```

## دوره‌های فعلی

- [ریاضیات مالی](courses/financial-mathematics/README.md)
- [Finance, FP&A & Business English](courses/finance-fpa/README.md)
