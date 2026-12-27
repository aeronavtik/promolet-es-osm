# Promolet.es OSM export (Spain)

Еженедельная выгрузка из OpenStreetMap для [карты магазинов](https://promolet.es/tiendas/) сайта Promolet.es: магазины испанских сетей
(список — `chains.json`), торговые центры и ориентиры (вокзалы, автовокзалы, рынки, мэрии, больницы, почта, церкви, музеи).

Раз в неделю, в субботу вечером (запасной запуск — во вторник), GitHub Actions скачивает с Geofabrik два файла: [Испанию](https://download.geofabrik.de/europe/spain.html)
и [Канарские острова](https://download.geofabrik.de/africa/canary-islands.html) (в файле Испании их нет), сливает их (`osmium merge`), отбирает нужные объекты
утилитой [osmium](https://osmcode.org/osmium-tool/), обрезает по границе страны (17 автономных сообществ, Сеута и Мелилья, admin_level=4),
`build.php` пишет файлы в формате ответа Overpass API (`food.json`, `other.json`, `places.json`, `meta.json`) и публикует их на GitHub Pages.
Магазинам без номера дома дописывается адрес здания, без города — муниципалитет (admin_level=8).

Список сетей меняется в коде сайта: `app/Stores/Import/Seed.php` → `php docs/osm-export-es/chains.php` → `chains.json` сюда.
В `meta.json` поле `missed` — самые частые бренды вне списка.

Данные © участники [OpenStreetMap](https://www.openstreetmap.org/copyright), лицензия ODbL.
