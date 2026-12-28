# Походження

`humanizer-ua` створено на основі MIT-проєкту
[`ilyautov/humanizer-ru`](https://github.com/ilyautov/humanizer-ru), автор
оригіналу - Ilya Utov.

Українська версія не є дослівним перекладом. Для неї заново укладено мовний
каталог, правила редагування, детермінований сканер і тести. Російський
морфологічний модуль `pymorphy3` не використовується, бо він не придатний для
української морфології.

## Перенесені уточнення

У v1.0.9 адаптовано редакторські уточнення `humanizer-ru` щодо
[планів](https://github.com/ilyautov/humanizer-ru/commit/21401843db2a816e63133ebb61a86dc1c9be7c69067),
[умов](https://github.com/ilyautov/humanizer-ru/commit/215b65aad103756324a105922332b88a2fcc0063d0c)
і збереження обох змістовних частин у протиставленнях
([216f8f97](https://github.com/ilyautov/humanizer-ru/commit/216f8f97a32bcb5ba926114c08aca0f03444b4bfae3),
[217bf33e](https://github.com/ilyautov/humanizer-ru/commit/217bf33e0d9abc307bfae54abf1fd65074a5f78b722)).
Переглянуто зміни до [коміту 6c9825db](https://github.com/ilyautov/humanizer-ru/commit/6c9825dbfa26b2831cc8aa1dd8bdd1473bc984c6)
включно.

У v1.0.8 адаптовано редакторські уточнення `humanizer-ru` v3.33 з
[коміту a691ed28](https://github.com/ilyautov/humanizer-ru/commit/a691ed28899e12c126280c0c436b5550c9f7f70c).
Переглянуто зміни до [коміту 193f4b84](https://github.com/ilyautov/humanizer-ru/commit/193f4b845e58effe56418da468b73a9e682ad240)
включно (v3.34).

У v1.0.7 адаптовано перевірку того, чи адресатові зрозуміле прохання,
а також умови й строк, якщо їх задано.
[Коміт 73741336 у `humanizer-ru`](https://github.com/ilyautov/humanizer-ru/commit/737413363841b8b95058d051e0ffac2e01e6c0fd).

У v1.0.6 ідею перевірки зв'язку чисел із контекстом і дослівності прямих
цитат адаптовано як ручний крок фінальної звірки.
[Коміт b6df5d9b у `humanizer-ru`](https://github.com/ilyautov/humanizer-ru/commit/b6df5d9b87d47ca288cce3a02da007da33221626).

У v1.0.5 адаптовано редакторські уточнення `humanizer-ru`: перевірку зв'язності після
власної правки з [коміту bd9a6d29](https://github.com/ilyautov/humanizer-ru/commit/bd9a6d29faa8189cef465646e78505545dcc5153)
та збереження варіантів і плейсхолдерів під час очищення службових реплік
із `references/chat-wrapper.md` у ревізії
[`3621b1ca`](https://github.com/ilyautov/humanizer-ru/commit/3621b1ca6b9a2f84f28f692222470dc25706255d).
Ідею виключення захищених Markdown-фрагментів реалізовано окремо для блоків
коду, однорядкового inline-коду й рядків цитат, без залежності від CommonMark-парсера.
Інші зміни цієї ревізії не позначено як перенесені.

Переглянуто останні редакторські уточнення
[`Vicarta/humanizer-en` у ревізії a0d38992](https://github.com/Vicarta/humanizer-en/commit/a0d389929742b6a9f88727c623650ea9b71e7f3f):
відповідні правила вже є в UA; код або текст із цієї ревізії не переносили.

