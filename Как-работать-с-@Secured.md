## Немного об "экшенах"

В момент авторизации, когда создается спринговский юзер `WebUserDetails` который реализует интерфейс `UserDetails`
1) мы запрашиваем в БД список экшенов для текущего пользователя
<table border="0" style="border-collapse:collapse">
<tr><th>role</th><th>action</th></tr>
<tr><td>admin</td><td>USER_DASHBOARD_VIEW</td></tr>
<tr><td>admin</td><td>USER_PROFILE_VIEW</td></tr>
<tr><td>admin</td><td>USER_LIST_VIEW</td></tr>
<tr><td>user</td><td>USER_PROFILE_VIEW</td></tr>
<tr><td>user</td><td>USER_DASHBOARD_VIEW</td></tr></table>

2) затем из этого списка создаем коллекцию `GrantedAuthority` - это перечень прав, доступных пользователю
3) отдаем его в конструктор `WebUserDetails`
4) теперь спринг знает все `GrantedAuthority` доступных авторизованному пользователю (их еще можем называть **экшены** или **права пользователя**)

## Атрибут Secured

Теперь когда спринг знает все права пользователя, мы можем использовать атрибут `@Secured`, благодаря которому проверка прав происходит автоматически.

Этот атрибут можно ставить над классом и методом.