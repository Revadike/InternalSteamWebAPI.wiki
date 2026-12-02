# GET /textfilter/gettextfilterdictionary

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `community.steamstatic.com`
> 
> **Path**: `/textfilter/gettextfilterdictionary`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `type` | string | No | The type |
> | `language` | string | No | Language |
> | `v` | string | No | Version, used for cache-control (any other key name would suffice too) |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> Returns a plain-text list of regular expressions (one per line) that match the filtered words.

## Example
```
GET https://community.steamstatic.com/textfilter/gettextfilterdictionary?type=profanity&language=english&v=1&origin=https://steam-chat.com/
```
```
f+[uvц]+[kк]+(ed|er|ing?)?
\w*f+[uvц]+[cс]+[kк]+\w*
c(oc?|aw)k\W*suc?k\w*
долбоебизм
c(o|ah|aw)c?k(s|ed)
долбаебов
ебланская
ебланский
заебёшься
захуячили
пидарский
съебаться
уебанский
уебищьное
ахуенная
ахуенную
ахуенный
выебаное
ебанному
ебанутые
ебланами
охуенный
пидарасы
уёбищная
уёбищный
въебали
въебать
ебанная
ебанное
ебанных
ебаного
ебаньки
ебонное
заебала
заебало
поебень
хуёвого
c(o|ah|aw)c?k
cumm(er|ing)
eбaного
xyйнуть
ахуели
дрочки
ебаная
ебаное
ебаной
ебаную
ебаные
ебаный
ебаным
ебаных
ебучий
пиздеж
пиздец
уёбища
уёбище
хуесос
хуетой
хуйнёй
хуёвая
хуёвый
你妈死了
妈的个逼
我去你的
c+u+n+t+\w*
eбaную
блядь
блять
дохуя
дрочи
ебало
ебать
н4еб4л
нахуй
нахуя
нехуй
нихуя
пизде
пизду
похуй
уебёт
хуета
хуету
хуйни
хуйню
хуйня
ёбаны
操你妈
操你妹
肏你妈
ахуе
ебал
ебут
сука
хули
хуям
cumshot
cumbag
jebane
pičku
бля
ебу
хуи
хуй
хуя
傻屄
傻逼
操死
臭逼
cums?
kurwa
kys
```