# Лаб 16 — Эцсийн нэгтгэсэн даалгавар (F.CSA313)

**Оюутан:** Х.Дэлгэр
**Оюутны код:** B222270835
**Хичээл:** F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026)

Хэрэгслийн хувилбар (`results/versions.txt`):

```
java version "24.0.2" 2025-07-15
Java(TM) SE Runtime Environment (build 24.0.2+12-54)
Java HotSpot(TM) 64-Bit Server VM (build 24.0.2+12-54, mixed mode, sharing)
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: C:\tools\apache-maven-3.9.16
Java version: 24.0.2, vendor: Oracle Corporation, runtime: C:\Program Files\Java\jdk-24
Default locale: en_US, platform encoding: UTF-8
OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"
```

## Төслийн тухай

`TicketPricing` — кино театрын тасалбарын үнийн логик. Javadoc дахь спецификациас тест дизайн гаргаж,
нуугдсан алдаануудыг тестээр илрүүлж, засаж, mutation score-оор тестийн чанарыг хэмжив.
Бүх өөрчлөлт хамгаалагдсан `main` руу PR + ногоон CI-аар орсон.

| Алхам | Нотолгоо |
|-------|----------|
| Тест дизайн (EP + BVA), тестээс ӨМНӨ commit | [`test-design.md`](test-design.md) |
| Эхлэлийн төлөв | `results/mvn-verify-start.txt`, `results/jacoco-start.csv`, `results/pit-start.txt` |
| Branch protection | `results/direct-push-rejected.txt` (GH013, push declined) |
| PR #1 — улаан тестүүд → засвар → ногоон | `results/mvn-test-red.txt`, `results/mvn-verify-fixed.txt` |
| PR #2 — mutation score | `results/pit-before.txt`, `results/pit-after.txt` |

## Эхлэлийн төлөв

Starter-ын 8 тест бүгд ногоон, мөрийн хамралт 100% (`jacoco-start.csv`: LINE_MISSED = 0), гэхдээ PIT:
**Generated 31 mutations Killed 23 (74%)** (`results/pit-start.txt`). Өөрөөр хэлбэл хамралт бүрэн байхад ч тестүүд код зөв эсэхийг шалгаагүй.

## Алдааны хүснэгт (PR #1)

`results/mvn-test-red.txt`: **Tests run: 26, Failures: 4, Errors: 0, Skipped: 0** — 4 тест унасан, гэхдээ шалтгаан нь кодын 3 өөр байрлал.

| Алдаа № | Мөр/код (`TicketPricing.java`) | Спецификаци юу гэдэг | Тест яаж барив | Төрөл |
|---|---|---|---|---|
| 1 | 36: `if (age <= 6)` | 0–5 нас үнэгүй, 6–17 нас 5000 | `basePriceAtBoundaries` [age=6]: `expected: <5000> but was: <0>` | Зааг (off-by-one) |
| 2 | 42: `if (age > 65)` | 65–120 нас 4000 | `basePriceAtBoundaries` [age=65]: `expected: <4000> but was: <10000>` | Зааг (`>` / `>=` андуурсан) |
| 3 | 55: `price = price + price / 20;` | Амралтын өдөр 20% нэмэгдэл | `finalPriceAtBoundaries` [30, true, 1]: `expected: <12000> but was: <10500>`; [30, true, 10]: `expected: <10200> but was: <8925>` | Тогтмол (`/ 20` = 5%, 20% бол `/ 5`) |

Засвар бүр тусдаа commit, зөвхөн `src/main` өөрчлөгдсөн:

- `fix(#1)`: `age <= 6` → `age <= 5`
- `fix(#2)`: `age > 65` → `age >= 65`
- `fix(#3)`: `price + price / 20` → `price * 120 / 100`

Засварын дараа `results/mvn-verify-fixed.txt`: **Tests run: 26, Failures: 0, Errors: 0, Skipped: 0**, Checkstyle ба JaCoCo хаалга давсан.

## Mutation testing (PR #2)

| Хэмжилт | Generated | Killed | Score | Файл |
|---|---|---|---|---|
| Эхлэл (starter) | 31 | 23 | 74% | `results/pit-start.txt` |
| Өмнө (PR #1-ийн дараа) | 31 | 31 | 100% | `results/pit-before.txt` |
| Дараа (PR #2) | 31 | 31 | 100% | `results/pit-after.txt` |

PR #1-ийн дараа PIT бүх 31 мутантыг алсан (амьд мутант 0) тул алах амьд мутант үлдээгүй. Шалтгаан: PR #1-ийн тестүүд ангийн заагийн хоёр талыг (5/6, 17/18, 64/65, 120/121, 0/1, 9/10) яг утгаар шалгадаг тул заагийг шилжүүлэх, нөхцөлийг устгах, арифметик үйлдлийг солих мутант бүр ядаж нэг тестийг унагаадаг. PR #2-т бүх насны ангид амралтын өдрийн нэмэгдэл ба бүлгийн хөнгөлөлтийг хослуулсан тестүүд (`finalPriceAcrossAgeClasses`, `finalPriceRejectsNegativeAgeInGroup`) нэмж, score-ыг хадгалсан (дараа нь 31/31).

Mutator тус бүрийн задаргаа (`RemoveConditional` ORDER/EQUAL × IF/ELSE — 16, `ConditionalsBoundary` — 7,
`Math` — 4, `PrimitiveReturns` — 4; нийт 31, бүгд KILLED) `results/pit-after.txt`-д байна. `ConditionalsBoundary` мутантуудыг (`<=` ↔ `<`,
`>=` ↔ `>`) BVA-гийн 5/6, 17/18, 64/65, 120/121, 0/1, 9/10 хос утгууд алсан; `Math` мутантуудыг
(`*` ↔ `/`) 12000, 10200, 8500 гэх мэт яг утгын assert-ууд алсан; `if (weekend)` нөхцөлийг устгасан
мутантыг амралтын өдрийн яг үнийн тест алсан.

## Branch protection-ийн тэмдэглэл

`main` дээрх `6537967 test: direct push` commit нь ruleset идэвхжээгүй байхад хийсэн анхны туршилт.
Ruleset-ийг (PR шаардах, `build` шалгалт, force push хориглох, bypass хоосон) идэвхжүүлсний дараа
дахин туршихад push татгалзагдсан (`results/direct-push-rejected.txt`). Force push хийгээгүй тул энэ
commit түүхэнд үлдсэн; README-д нэмэгдсэн "test" мөрийг PR #2 арилгасан.

## Review

PR #1-ийг `review-checklist.md`-ийн чиглэлээр self-review хийж, PR дээр inline сэтгэгдэл үлдээсэн
(Correctness — зааг утгууд, Tests — сул assert, Readability — 120/100 тогтмолын утга).

## Дүгнэлт

Equivalence partitioning нь насны 6, finalPrice-ийн 6 ангийг тодорхойлж, boundary value analysis нь
ангиудын ирмэг дээрх утгуудыг сонгоход тусалсан. 1, 2-р алдаа (6 болон 65 нас) яг ангийн заагт
байсан тул зөвхөн BVA-гийн 6 ба 65 утгууд л тэднийг барьсан. 3-р алдаа заагийн биш, тогтмолын алдаа
байсан бөгөөд үүнийг амралтын өдрийн ЯГ үнийг (12000) спецификациас тооцож шалгасан тест барьсан.
Starter-ын 8 тест юу ч олоогүй, учир нь бүгд ангийн дундаас авсан "аюулгүй" утга (3, 12, 30, 70 нас)
ашигласан бөгөөд амралтын өдрийн тест зөвхөн "үнэ өссөн" эсэхийг шалгаж хэмжээг нь шалгаагүй.
Хамралт 100% байсан ч энэ нь мөр бүр ажилласныг л харуулдаг, үр дүн зөв эсэхийг хэлдэггүй.
Mutation score харин кодонд жижиг өөрчлөлт хийхэд тест унах эсэхийг хэмждэг тул сул тестийг шууд
илчилсэн: starter дээр 74%, зааг тестүүдийн дараа 100%. Тестийг кодоос биш спецификациас
бичсэн нь чухал байсан — кодыг харж хүлээгдэх утга бичсэн бол 6 нас 0 гэдгийг "зөв" гэж батлах байсан.
Бодит ажилд би шинэ функц бүрт эхлээд EP/BVA хүснэгт гаргаж, PR-ыг ногоон CI, хамралтын хаалга,
mutation score-оор шалгаж, хамгаалагдсан branch-аар merge хийх урсгалыг хэрэглэнэ.