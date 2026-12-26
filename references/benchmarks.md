# UX Text Benchmarks

Read this when you need a concrete length or reading-level target to judge a string against, or when a stakeholder asks why a piece of copy is "too long".

These are research-backed starting points, not hard limits. A string that misses a target but reads clearly wins over one that hits it and does not.

## Sentence Length Targets

**By content type**
- **Buttons/CTAs**: 2-4 words ideal, 6 words maximum
- **Titles**: 3-6 words, 40 characters maximum
- **Error messages**: 12-18 words including the solution
- **Instructions**: 20 words maximum, 14 ideal
- **Body copy**: 15-20 words per sentence average
- **Notifications**: 10-15 words for title plus body

**Comprehension rates**
- 8 words or fewer: 100% user comprehension
- 14 words or fewer: 90% user comprehension
- 25 words: the ceiling before comprehension drops sharply

## Character and Line Length

- **Line length**: 40-60 characters for maximum readability
- **Button labels**: 15-25 characters
- **Page titles**: 30-50 characters
- **Notification titles**: 35-45 characters

Leave headroom for translation: translations run longer than English, German most of all (about 30-40%). Take the per-language figures from `accessibility-guidelines.md` (same folder) ("Writing for Translation") before fixing a string to a tight character budget.

## Reading Level Guidelines

**By audience**
- **General public**: 7th-8th grade (Flesch-Kincaid)
- **Professional tools**: 9th-10th grade
- **Technical products**: 10th-11th grade
- **Specialized fields**: 11th-12th grade, only when necessary

Default to the general-public target unless the screen is genuinely for a technical user.

**Testing tools**
- Hemingway Editor: highlights complex sentences
- Readable.com: multiple readability scores
- Microsoft Word: built-in Flesch-Kincaid scoring
