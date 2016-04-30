## API пользователя
Адрес web-service: https://aqueous-tundra-17545.herokuapp.com  
Все ответы сервера в формате JSON.

***
## NEW!  
Во всех запросах кроме авторизации пользователя должен присутствовать ключ **token**.
В GET,DELETE запросах он передается как параметр запроса. В POST, PATCH передается в теле запроса со всеми остальными параметрами.  
  **token** - md5 хэш(userpassword + salt + username).  
  Пример: GET /sites http://www.statist.ru/total_statisticsite=lenta.ru&token=5c9759bc924a2e9ccfa64afge7b0668f   
Пример: POST /sites http://www.statist.ru/total_statistic?site=rambler (токен в теле запроса вместе с ключами name, url, user_id)  
  Пример ошибок:    
[{error: ["Authentication error!"]}] - пользователь не авторизовался.   
[{error: ["Permission error!"]}] - у пользователя нет прав.

Новое в запросах:
  * **Новые методы**: POST /users и POST /signin. Подробности ниже. 
  * У таблицы keywords добавилось два ключа: user_2 и distance. 
  * У таблиц persons и sites добавился **обязательный** ключ user_id. Передается в теле запроса со всеми остальными параметрами. 
  * В POST запросе к таблице sites должен присутствовать **обязательный** ключ - url. В PATCH запросе он не обязателен. Передается в теле запроса со всеми остальными параметрами.

***
 
 
### Просмотр общей статистики  
* **url:** GET /total_statistic
* **params:**  
  +  site
  +  token  
    Пример:  http://www.statist.ru/total_statistic?site=lenta.ru&token=tvgtryetrytg5y5uytr6uuhythu    
* **response format:** массив, включающий в себя объекты/hash c ключами rank, query_word, site, last_scan_date, отсортированный по rank на уменьшение.  
Пример ответа: [{rank: 100500, query_word: "Putin", site: "lenta.ru", last_scan_date: "2016-04-02T12:40:12"}, {rank: 100, query_word: "Medvedev", site: "lenta.ru", last_scan_date: "2016-04-02T12:40:12"}] 

### Просмотр ежедневной статистики (за период)
* **url** GET /day_statistic
* **params:**
  + site
  + query_word
  + start_date (%Y-%m-%d %h:%i:%s)
  + end_date   (%Y-%m-%d %h:%i:%s)
  + token  
Пример: http://www.statist.ru/day_statistic?site=lenta.ru&query_word=Medvedev&start_date=2016-04-02&end_date=2016-04-07&token=tvgtryetrytg5y5uytr6uuhythu
* **response format:** массив, включающий в себя объекты/hash c ключами rank, date. Последний hash в массиве содержит один ключ total_rank.  
Пример ответа: [{rank: 100, date: "2016-04-02T12:40:12"}, {rank: 100, date: "2016-04-02T12:40:12"}, {}, ... {total_rank: 150}]  
Пример ответа, если в запросе была ошибка: [{error: "error_message"}]  

## API администратора\пользователя
  + **Добавление в таблицу**  
    * **url:** POST /persons, /sites, /persons/{person_id}/keywords  
    * **body** Описаны параметры для разных таблиц.Тело запроса должно содержать следующие параметры:
     * users:  username, password(длина не менее 6 символов), token  
     * sites: name, url, user_id, token  
     * persons: name, user_id, token  
     * keywords: name, name_2(не обязательно), distance(не обязательно), person_id, token  
      Пример: http://www.statist.ru/site, http://www.statist.ru/persons/1/keywords. 
    * **response format**
     * Для администратора: Массив, содержащий hash/объекты всех строк таблицы.
     * Для пользователя: Массив, содержащий hash/объекты всех строк таблицы, принадлежащих данному пользователю.
    Пример: [{"id":32,"name":"nnm.me","created_at":"2016-04-09T15:59:48.000Z","updated_at":"2016-04-09T15:59:48.000Z"},    {"id":42,"name":"geekbrains","created_at":null,"updated_at":null}]
  + **Редактирование элемента таблицы**  
    * **url:** PATCH /persons/{persons_id}, /sites/{site_id}, /persons/{person_id}/keywords/{keyword_id}  
      Пример: http://www.statist.ru/persons/1, http://www.statist.ru/persons/2/keywords/3   
    * **body** Описаны параметры для разных таблиц.Тело запроса должно содержать следующие параметры:  
      * users:  username, password, token  
      * sites:  name, url, user_id, token  
      * persons: name,user_id, token  
      * keywords: name, name_2(не обязательно), distance(не обязательно), person_id, token   
    * **response format:**   
      * Для администратора: Массив, содержащий hash/объекты всех строк таблицы.
      * Для пользователя: Массив, содержащий hash/объекты всех строк таблицы, принадлежащих данному пользователю.   
      Пример:  [{"id":2,"name":"Putin","created_at":"2016-04-10T07:02:27.000Z","updated_at":"2016-04-10T07:02:27.000Z"},{"id":12,"name":"Medvedev","created_at":"2016-04-10T07:02:34.000Z","updated_at":"2016-04-10T07:02:34.000Z"}]
  + **Удаление элемента таблицы**  
    * **url:** DELETE /persons/{persons_id}, /sites/{site_id}, /persons/{person_id}/keywords/{keyword_id}  
      * **params**
        * token  
    Пример http://www.statist.ru/persons/1?token=tvgtryetrytg5y5uytr6uuhythu  
    * **response format:**  
      * Для администратора: Массив, содержащий hash/объекты всех строк таблицы.
      * Для пользователя: Массив, содержащий hash/объекты всех строк таблицы, принадлежащих данному пользователю.
Пример:  [{"id":2,"name":"Putin","created_at":"2016-04-10T07:02:27.000Z","updated_at":"2016-04-10T07:02:27.000Z"},{"id":12,"name":"Medvedev","created_at":"2016-04-10T07:02:34.000Z","updated_at":"2016-04-10T07:02:34.000Z"}]
  + **Получение коллекции**
    * **url:** GET /persons, /sites, /persons/{person_id}/keywords, /users(только для администратора)
      * **params**
        * token  
          Пример: http://www.statist.ru/site?token=tvgtryetrytg5y5uytr6uuhythu, http://www.statist.ru/persons/1/keywords?token=tvgtryetrytg5y5uytr6uuhythu  
    * **response format:**  
      * Для администратора: Массив, содержащий hash/объекты всех строк таблицы.
      * Для пользователя: Массив, содержащий hash/объекты всех строк таблицы, принадлежащих данному пользователю. 
    Пример: [{"id":1,"name":"rambler.ru","created_at":"2016-04-06T15:53:46.000Z","updated_at":"2016-04-06T15:53:46.000Z"},{"id":2,"name":"lenta.ru","created_at":"2016-04-06T15:53:52.000Z","updated_at":"2016-04-06T15:53:52.000Z"}]  
  + **Авторизация**
    * **url** POST /signin
    * **body** 
      * username
      * password
    * **response format:**
      Массив, содержащий хэш/объект с ключом token
      Пример: [{"token":"9a82a3ca5d5b5fb6b5545ae143fe9022", "id": 2, "username": "user"}]
  + **Восстановление пароля**  
    На почту придет новый пароль.
    * **url** POST /restore_password
    * **body**
      * username   
  + **Формат ошибок**  
Массив, содержащий hash c ключом error, который в свою очередь включает в себя ключи с именами колонок таблиц не прошедших валидацию или с именем таблицы.  
  Пример:  
  [{"error":{"persons":  ["person not found"] }]    - POST /persons/1000/keywords ,  
  [{"error":{"person_id":["can't be blank"]   }}]   - PATCH /persons/1/keywords,  
  [{"error":{"name":["can't be blank"]}}]           - PATCH /sites
  
    
***