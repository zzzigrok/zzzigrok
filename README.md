<p align="center">
  <img src="./assets/evening.svg" width="100%" alt="Григорий (@zzzigrok) — AI Engineer, Python и Go. Вечерняя Москва, компьютер и рыжий кот.">
</p>

Я обучаю **русскоязычные LLM** и оптимизирую их для домашних видеокарт. Хочу, чтобы с моделью можно было работать без интернета и оплаты за каждый токен. На **Go** пишу инструменты для разработчиков ботов.

<p>
  <a href="https://t.me/ultrahyperus"><img src="./assets/telegram.svg" height="34" alt="Telegram @ultrahyperus"></a>
  <a href="mailto:takeshelgaas@gmail.com"><img src="./assets/email.svg" height="34" alt="Почта takeshelgaas@gmail.com"></a>
</p>

## <img src="./assets/studio.svg" width="24" align="absmiddle" alt=""> Tolstoy AI Studio

<p align="center">
  <a href="https://github.com/zzzigrok/Tolstoy-CLI"><img width="49%" src="./assets/cli.svg" alt="Tolstoy-CLI — обучение русскоязычных моделей в терминале"></a>
  <a href="https://github.com/zzzigrok/tolstoy-2.1"><img width="49%" src="./assets/tolstoy.svg" alt="Tolstoy 2.1 — генерация текста в стиле русской классики"></a>
  <br>
  <a href="https://github.com/zzzigrok/Pythagoras-1.0"><img width="49%" src="./assets/math.svg" alt="Pythagoras 1.0 — трансформер для решения арифметических задач"></a>
  <a href="https://github.com/zzzigrok/repin-2.0"><img width="49%" src="./assets/repin.svg" alt="Repin 2.0 — как GAN учится рисовать цифры из случайного шума"></a>
</p>

<details>
<summary><b>Что внутри проектов</b></summary>

- **[Tolstoy-CLI](https://github.com/zzzigrok/Tolstoy-CLI)** готовит датасеты, обучает токенизатор для кириллицы и позволяет следить за расходом видеопамяти.
- **[Tolstoy 2.1](https://github.com/zzzigrok/tolstoy-2.1)** учится на прозе Льва Толстого. Лингвистический анализ помогает оценить разнообразие слов и сложность предложений.
- **[Pythagoras 1.0](https://github.com/zzzigrok/Pythagoras-1.0)** учится на синтетических примерах. В основе модели — трансформер с собственным токенизатором чисел.
- **[Repin 2.0](https://github.com/zzzigrok/repin-2.0)** обучает генератор и дискриминатор на MNIST. По сохранённым образцам можно проследить, как на каждой эпохе меняется почерк модели.

</details>

## <img src="./assets/tools.svg" width="24" align="absmiddle" alt=""> Инструменты

**[TeleMock](https://github.com/zzzigrok/telemock)** эмулирует Telegram Bot API. С ним я проверяю, как бот реагирует на ошибки `429` и `500`.

**[TeleMetric](https://github.com/zzzigrok/telemetric)** показывает нагрузку, время ответа и расход памяти прямо в Telegram.

**[ChaosWire](https://github.com/zzzigrok/chaoswire)** имитирует сбои сети. Можно добавить задержку или оборвать соединение прямо во время теста.

<details>
<summary><b>Ещё проекты и утилиты</b></summary>

### Telegram

- **[TelePromptCache](https://github.com/zzzigrok/telepromptcache)** находит похожие запросы и возвращает ответ из кэша без повторного вызова LLM.
- **[TG-Vault](https://github.com/zzzigrok/tg-vault)** даёт доступ к файлам в приватном канале через S3 API.
- **[MasterGo](https://github.com/zzzigrok/mastergo)** помогает бьюти-мастерам вести расписание и принимать записи через Telegram Mini App.

### Утилиты

- **[log-errors](https://github.com/zzzigrok/log-errors)** — анализатор логов CI/CD на Rust.
- **[envcheck](https://github.com/zzzigrok/envcheck)** проверяет переменные окружения по JSON Schema.
- **[RepoGroomer](https://github.com/zzzigrok/repogroomer)** находит заброшенные репозитории и помогает очистить кэш зависимостей.
- **[Chitai-Gorod Parser](https://github.com/zzzigrok/chitai-gorod-parser)** собирает данные о книгах и выгружает их в CSV или XLSX.

</details>

<p>
  <a href="https://github.com/zzzigrok?tab=repositories"><img src="./assets/repos.svg" height="34" alt="Все репозитории"></a>
</p>

## <img src="./assets/stack.svg" width="24" align="absmiddle" alt=""> Мой стек

**Языки** · `Python` `Go` `TypeScript` `Kotlin`<br>
**Модели** · `PyTorch` `Transformers` `llama.cpp` `GGUF` `vLLM`<br>
**Инструменты** · `Git` `Linux` `WSL 2` `Docker` `CMake` `GitHub Actions`<br>
**Веб** · `HTML` `CSS` `JavaScript` `Playwright`

<details>
<summary><b>Что изучаю и читаю</b></summary>

- **Память видеокарты.** Изучаю QLoRA, DoRA и GaLore при дообучении. Проверяю, как квантизация INT4 и INT8 влияет на качество ответов.
- **Длинный контекст.** Разбираюсь в RingAttention и FlashAttention-3, пробую реализовать механизм внимания на CUDA и Triton.
- **Скорость генерации.** Изучаю спекулятивное декодирование в Medusa и EAGLE-2, а также запуск моделей через SGLang, TensorRT-LLM и ONNX Runtime.
- **Архитектуры.** Изучаю, как DeepSeek-V3 и Mixtral распределяют токены между экспертами. Ещё интересуюсь дистилляцией, RLHF и DPO.

### Книги

- *Build a Large Language Model (From Scratch)* — Sebastian Raschka
- *Designing Machine Learning Systems* — Chip Huyen
- *Deep Learning* — Ian Goodfellow, Yoshua Bengio, Aaron Courville

</details>

<details>
<summary><b>Как я работаю с моделями</b></summary>

- Подбираю русскоязычные данные и проверяю, как токенизатор разбивает кириллицу.
- Храню модели в открытых форматах GGUF, ONNX и safetensors, чтобы их можно было переносить между инструментами.
- Фиксирую версии данных, токенизатора, весов и параметры запуска для повторения экспериментов.
- Слежу за расходом памяти и стоимостью генерации. Берусь за C++ и CUDA, когда нахожу узкое место в PyTorch.

</details>

## <img src="./assets/activity.svg" width="24" align="absmiddle" alt=""> Активность

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zzzigrok/zzzigrok/output/github-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/zzzigrok/zzzigrok/output/github-snake.svg" width="100%" alt="Змейка собирает клетки в моём календаре активности на GitHub">
</picture>

> «Если модель не помещается в память моего ноутбука — это не моя модель».

**Открыт к совместным проектам.** Если вы обучаете первую модель или хотите вместе поработать над локальными LLM, пишите в [Telegram](https://t.me/ultrahyperus) или [на почту](mailto:takeshelgaas@gmail.com).

<img src="./assets/night.svg" width="100%" alt="">
