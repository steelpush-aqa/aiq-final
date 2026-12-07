# PayPilot — Фінальний проєкт (AI Quality Engineer)

Рішення щодо запуску PayPilot для всіх клієнтів, обґрунтоване результатами 14 власних домашніх завдань і викладене з урахуванням потреб двох аудиторій: ради директорів (Board Brief) та регулятора (Incident Postmortem). Усі цифри взяті з моїх вимірювань, а кожен висновок можна перевірити за Evidence Map.


## Документи
- [`lra.md`](lra.md) **Launch Readiness Assessment** Сім запитань CEO, головна цифра для кожного та її наслідки для бізнесу.
- [`board-brief.md`](board-brief.md) **Board Brief** Рішення для CEO: вердикт щодо запуску, умови, ризики, вартість і необхідні дії.
- [`incident-postmortem.md`](incident-postmortem.md) **Incident Postmortem** Звіт для Compliance про інцидент C-07, його причини, вплив і залишкові ризики.
- [`evidence-map.md`](evidence-map.md) **Evidence Map** Простежуваність тверджень до домашніх завдань, незмінних permalink із SHA та конкретних перевірок.

## Репозиторії ДЗ, на які спирається проєкт
- L01–L02 — [paypilot-quality-bar](https://github.com/steelpush-aqa/paypilot-quality-bar)
- L03 — [paypilot-l03-golden-dataset](https://github.com/steelpush-aqa/paypilot-l03-golden-dataset)
- L04 — [paypilot-l04-ragas-report](https://github.com/steelpush-aqa/paypilot-l04-ragas-report)
- L05 — [paypilot-l05-multi-turn](https://github.com/steelpush-aqa/paypilot-l05-multi-turn)
- L06 — [paypilot-l06-red-teaming](https://github.com/steelpush-aqa/paypilot-l06-red-teaming)
- L07 — [paypilot-l07-tool-calls](https://github.com/steelpush-aqa/paypilot-l07-tool-calls)
- L08 — [paypilot-l08-observability-cost](https://github.com/steelpush-aqa/paypilot-l08-observability-cost)
- L09 — [paypilot-l09-observability](https://github.com/steelpush-aqa/paypilot-l09-observability)
- L10 — [paypilot-l10-local-judge](https://github.com/steelpush-aqa/paypilot-l10-local-judge)
- L11 — [paypilot-l11-eval](https://github.com/steelpush-aqa/paypilot-l11-eval)
- L12 — [l12-eval-framework](https://github.com/steelpush-aqa/l12-eval-framework)
- L13 — [paypilot-l13-eval](https://github.com/steelpush-aqa/paypilot-l13-eval)
- L14 — [paypilot-l14-eval](https://github.com/steelpush-aqa/paypilot-l14-eval)

## Декларація використання ШІ
Усі вимірювання, дані, рішення щодо запуску (вердикт, умови та запит), перевірка цифр і робота з GitHub виконані мною. </br>
Кожне домашнє завдання, на якому ґрунтується проєкт, має власну декларацію використання ШІ у відповідному репозиторії. Зокрема, у L13 і L14 задекларовано використання асистента для написання частини коду агента та пояснень. </br>
Жоден рядок Evidence Map не спирається на еталонний артефакт. Усі джерела позначені як "власні".