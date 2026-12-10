# great-store-system

Учебный интернет-магазин электронных музыкальных инструментов. На проекте можно освоить React и TypeScript через разработку витрины, корзины, личного кабинета и админки. В ассортименте будут синтезаторы, сэмплеры, драм-машины, грувбоксы, секвенсоры, MIDI-контроллеры и музыкальный софт.

## Что будет в магазине

- **Витрина** с поиском, фильтрами по бренду и категории и карточками товаров с характеристиками.
- **Корзина и оформление заказа** с изменением количества, итоговой суммой и формой покупателя.
- **Кабинет покупателя** с профилем и историей заказов.
- **Админка** для добавления и редактирования товаров, цен и остатков.

## Планируемый стек

| Часть проекта | Технологии и задачи |
| --- | --- |
| Фронтенд | React, TypeScript и Vite для разработки и сборки приложения. |
| Маршрутизация | React Router для витрины, кабинета покупателя и админки. |
| Корзина | Redux Toolkit и React Redux. У позиции хранятся `productId` и количество. Селектор суммирует количество для счётчика в шапке. |
| Серверные данные | GraphQL и Apollo Client для каталога, цен, остатков, профиля и заказов. |
| Формы | React Hook Form для оформления заказа и редактирования товара. |
| Интерфейс | SCSS Modules для стилей. Storybook для разработки и просмотра компонентов в разных состояниях. |
| Бэкенд | Node.js и TypeScript, GraphQL Yoga для API, SQLite для хранения данных. |
| Тестирование | Vitest и React Testing Library для логики и компонентов. Playwright для сквозных сценариев, например от карточки товара до подтверждения заказа. |
| CI | GitHub Actions для запуска тестов и сборки при pull request. |

Apollo Client отвечает за состояние серверных данных. При оформлении заказа бэкенд пересчитывает сумму по актуальным ценам и проверяет остатки. SQLite подходит для учебного магазина с одним сервером. [Apollo Client](https://www.apollographql.com/docs/react/get-started) · [GraphQL Yoga](https://the-guild.dev/graphql/yoga-server/docs) · [SQLite](https://www.sqlite.org/whentouse.html)

## Данные для витрины

[products.json](products.json) содержит 425 позиций от 82 брендов. Это подборка из открытых каталогов продавцов и производителей, собранная 10 декабря 2026 года. В ней есть Roland SP-404MKII, обе версии Ableton Push 3, синтезаторы и драм-машины Behringer, семейство Native Instruments Maschine, серии OP, EP и Pocket Operator от Teenage Engineering, а также инструменты Akai, Korg, Casio, M-VAVE, Arturia, Waldorf, Yamaha, Polyend и Medeli и редакции Bitwig Studio. [Thomann](https://www.thomannmusic.com/synthesizers.html) · [Sweetwater](https://www.sweetwater.com/c643--Drum_Machines_and_Samplers?pn=all) · [Native Instruments](https://www.native-instruments.com/products/maschine) · [Teenage Engineering](https://teenage.engineering/products) · [Ableton](https://www.ableton.com/en/shop/push/) · [Bitwig](https://www.bitwig.com/buy/)

У Elektron представлены сэмплеры, синтезаторы, грувбоксы и Analog Heat +FX. У Novation есть линейки Launchkey, Launchpad и FLkey, а также пэдовые контроллеры FLpad. Zoom представлен гитарными, басовыми, акустическими и вокальными процессорами, педалями MultiStomp и лупером MS-90LP+. [Elektron](https://www.elektron.se/shop/instruments) · [Novation](https://novationmusic.com/categories/new) · [Zoom](https://zoomcorp.com/en/us/multi-effects/)

Среди гитарных педалей есть овердрайвы, дисторшны, фуззы, модуляция, дилеи, ревербераторы, тюнеры и луперы. Среди микшеров есть компактные аналоговые пульты, линейный микшер для синтезаторов и цифровые модели с многодорожечной записью. MIDI-контроллеры включают отдельные пэды, сетки для запуска клипов, мини-клавиатуры и 88-клавишные модели с молоточковой механикой. [Boss](https://www.thomann.de/de/boss.html) · [Микшеры](https://www.thomann.de/de/mischpulte.html) · [Akai Professional](https://www.thomann.de/de/akai_professional.html)

| Поля | Что в них хранится |
| --- | --- |
| `id`, `name`, `brand`, `model` | Строковый идентификатор, полное название, бренд и модель. |
| `category`, `productType`, `description` | Категория, тип товара (`hardware` или `software`) и краткое описание на русском. |
| `specifications` | Подтверждённые характеристики устройства, включая каналы, эффекты, разъёмы, питание, размеры и вес, когда они указаны в источнике. |
| `specificationSources` | Ссылки на руководства производителей и технические карточки продавцов. |
| `year`, `retailerListedSince` | Год выхода и, если указан продавцом, месяц появления в его каталоге в формате `YYYY-MM`. |
| `price`, `currency` | Числовая цена в валюте источника (`EUR` или `USD`). Цена может быть акционной. |
| `image`, `imageSourceUrl` | Относительный путь к WebP и ссылка на исходное изображение. |
| `sourceUrl`, `priceSourceUrl`, `yearSourceUrl`, `catalogDate` | Страница модели, источники цены и года выхода, дата сбора данных. |

`null` в `price` и `year` означает, что цену или год выхода подтвердить не удалось. Цены зависят от страны и магазина. Для итоговой суммы заказа потребуется единая валюта.

В `specifications.connections` у каждого разъёма есть назначение (`role`). Направление (`direction`), физический тип (`connector`) и количество (`count`) указываются по данным источника. Например, вход XLR, выход для наушников 3,5 мм и порт USB‑C хранятся как отдельные элементы.

`inputChannels` означает число входных каналов, `recordingTracks` — число дорожек записи, а `usbInputChannels` и `usbOutputChannels` — число каналов USB-аудиоинтерфейса. `effectsCount` — число доступных типов эффектов, а `maxSimultaneousEffects` — сколько эффектов можно запустить одновременно. Размеры в `dimensionsMm` указаны в миллиметрах, вес в `weightG` — в граммах.

Миниатюры лежат в [assets/products/](assets/products/) и имеют размер до 220 px по длинной стороне. В `image` пути указаны относительно корня репозитория.
