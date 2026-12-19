# Лаб 16 — Тест дизайны хүснэгт (Хэсэг 1)

Спецификаци — `TicketPricing.java`-гийн Javadoc. Хүлээгдэх үр дүнг ЗӨВХӨН спецификациас тооцсон,
кодыг "үнэн" гэж аваагүй.

## 1. Equivalence partitioning — ангиуд

basePrice(age):

| № | Анги | Муж | Хүлээгдэх үр дүн |
|---|------|-----|------------------|
| E1 | Хүчингүй доод | age < 0 | IllegalArgumentException |
| E2 | Багачууд | 0 <= age <= 5 | 0 |
| E3 | Хүүхэд | 6 <= age <= 17 | 5000 |
| E4 | Том хүн | 18 <= age <= 64 | 10000 |
| E5 | Ахмад | 65 <= age <= 120 | 4000 |
| E6 | Хүчингүй дээд | age > 120 | IllegalArgumentException |

finalPrice(age, weekend, groupSize)-ийн нэмэлт хэмжигдэхүүнүүд:

| № | Анги | Муж/утга | Хүлээгдэх нөлөө |
|---|------|----------|-----------------|
| F1 | Хүчингүй бүлэг | groupSize < 1 | IllegalArgumentException |
| F2 | Жижиг бүлэг | 1 <= groupSize <= 9 | Хөнгөлөлтгүй |
| F3 | Том бүлэг | groupSize >= 10 | Нэмэгдлийн дараах үнээс 15% хөнгөлөлт (`* 85 / 100`) |
| F4 | Ажлын өдөр | weekend = false | Нэмэгдэлгүй |
| F5 | Амралтын өдөр | weekend = true | Суурь үнэ дээр 20% нэмэгдэл (`* 120 / 100`) |
| F6 | Хүчингүй нас | age < 0 эсвэл age > 120 | basePrice-аас IllegalArgumentException |

Тооцооны жишээ (спецификациас): том хүн, амралтын өдөр = 10000 * 120 / 100 = 12000;
түүн дээр 10+ бүлэг = 12000 * 85 / 100 = 10200. Хүүхэд амралтын өдөр = 6000, ахмад = 4800.

## 2. Boundary value analysis — зааг утгууд

| Зааг | Тестлэх утгууд | Яагаад |
|------|----------------|--------|
| E1 / E2 | -1, 0 | Хүчингүй / багачуудын зааг |
| E2 / E3 | 5, 6 | Үнэгүй / хүүхдийн зааг (6 нас аль хэдийн 5000) |
| E3 / E4 | 17, 18 | Хүүхэд / том хүний зааг |
| E4 / E5 | 64, 65 | Том хүн / ахмадын зааг (65 нас аль хэдийн 4000) |
| E5 / E6 | 120, 121 | Ахмад / хүчингүй дээд зааг |
| F1 / F2 | 0, 1 | Хүчингүй / хамгийн жижиг бүлэг |
| F2 / F3 | 9, 10 | Хөнгөлөлтгүй / хөнгөлөлттэй бүлгийн зааг |
| F4 / F5 | false, true | Нэмэгдлийн яг хэмжээ (20%) — зөвхөн "их байна" биш |

## 3. Тестийн төлөвлөгөө

| ID | Дуудлага | Хүлээгдэх үр дүн | EP/BVA эх |
|----|----------|------------------|-----------|
| T1 | basePrice(-1) | IllegalArgumentException | E1 зааг |
| T2 | basePrice(0) | 0 | E2 доод зааг |
| T3 | basePrice(5) | 0 | E2 дээд зааг |
| T4 | basePrice(6) | 5000 | E3 доод зааг |
| T5 | basePrice(17) | 5000 | E3 дээд зааг |
| T6 | basePrice(18) | 10000 | E4 доод зааг |
| T7 | basePrice(64) | 10000 | E4 дээд зааг |
| T8 | basePrice(65) | 4000 | E5 доод зааг |
| T9 | basePrice(120) | 4000 | E5 дээд зааг |
| T10 | basePrice(121) | IllegalArgumentException | E6 зааг |
| T11 | finalPrice(30, false, 0) | IllegalArgumentException | F1 зааг |
| T12 | finalPrice(30, false, -1) | IllegalArgumentException | F1 |
| T13 | finalPrice(30, false, 1) | 10000 | F2 доод зааг, F4 |
| T14 | finalPrice(30, false, 9) | 10000 | F2 дээд зааг |
| T15 | finalPrice(30, false, 10) | 8500 | F3 доод зааг |
| T16 | finalPrice(30, true, 1) | 12000 | F5 (нэмэгдлийн яг хэмжээ) |
| T17 | finalPrice(30, true, 10) | 10200 | F5 + F3 (нэмэгдэл түрүүлж, хөнгөлөлт дараа) |
| T18 | finalPrice(121, false, 1) | IllegalArgumentException | F6 |

T1–T10 → `basePriceAtBoundaries`, `basePriceRejectsInvalidAge` (@ParameterizedTest);
T11–T18 → `finalPriceRejectsInvalidGroup`, `finalPriceAtBoundaries`, `finalPriceRejectsInvalidAge`.
