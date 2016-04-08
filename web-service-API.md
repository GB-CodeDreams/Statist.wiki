## API пользователя

**Писал навеселе и по памяти. Правда >= 95 %. Завтра перепроверю.**  

Все ответы сервера в формате JSON. 
 
### Просмотр общей статистики  
* **url:** GET /total_statistic
* **params:**  
  +  site  
    Пример:  http://www.statist.ru/total_statistic?site=lenta.ru  
* **response format:** массив, включающий в себя объекты/hash c ключами rank, query_word, site, last_scan_date, отсортированный по rank на уменьшение.  
Пример ответа: [{rank: 100500, query_word: "Putin", site: "lenta.ru", last_scan_date: "2016-04-02T12:40:12"}, {rank: 100, query_word: "Medvedev", site: "lenta.ru", last_scan_date: "2016-04-02T12:40:12"}] 

### Просмотр ежедневной статистики (за период)
* **url** GET /day_statistic
* **params:**
  + site
  + query_word
  + start_date (%Y-%m-%d %h:%i:%s)
  + end_date   (%Y-%m-%d %h:%i:%s)  
Пример: http://www.statist.ru/day_statistic?site=lenta.ru&query_string=Medvedev&start_date=2016-04-02&end_date=2016-04-07
* **response format:** массив, включающий в себя объекты/hash c ключами rank, data. Последний hash в массиве содержит один ключ total_rank.  
Пример ответа: [{rank: 100, query_word: "Putin", site: "rambler", date: "2016-04-02T12:40:12"}, {rank: 100, query_word: "Putin", site: "rambler", date: "2016-04-02T12:40:12"}, {}, ... {total_rank: 150}]  
Пример ответа, если в запросе была ошибка: [{error: "error_message"}]