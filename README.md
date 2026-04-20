# Flashcard CLI

`csa311_hw1.pdf`-ийн дагуу хийсэн Maven төсөл.

## Онцлогууд

- Интерактив командын мөрийн flashcard систем
- `--order random|worst-first|recent-mistakes-first`
- `--repetitions <num>`
- `--invertCards`
- `CardOrganizer` interface болон `RecentMistakesFirstSorter` хэрэгжилт
- `SPEED`, `CORRECT`, `REPEAT`, `CONFIDENT` achievements

## Cards file format

Файл нь UTF-8 текст байна. Мөр бүр нэг карт бөгөөд `question|answer` форматаар бичнэ.

- Хоосон мөр болон `#`-оор эхэлсэн мөрүүдийг алгасна
- `\|` ашиглан pipe тэмдэгт, `\\` ашиглан backslash escape хийж болно

Жишээ:

```text
# sample-cards.txt
Capital of Mongolia|Ulaanbaatar
2 + 2|4
What symbol separates a card\?|pipe \|
```

## Ажиллуулах

```bash
mvn clean package
java -jar target/flashcard-1.0.0-SNAPSHOT.jar sample-cards.txt --order recent-mistakes-first --repetitions 2
```

Тусламж:

```bash
java -jar target/flashcard-1.0.0-SNAPSHOT.jar --help
```

## Build checks

```bash
mvn test
mvn site
```

## Тайлбар

- Хариулт шалгахдаа том/жижиг үсэг болон илүүдэл whitespace-ийг үл тооно
- `SPEED` achievement нь нэг round-ийн дундаж хариулах хугацаа 5 секундээс бага үед нээгдэнэ
- `CORRECT` achievement нь хамгийн сүүлийн round-д бүх карт зөв хариулсан үед нээгдэнэ
