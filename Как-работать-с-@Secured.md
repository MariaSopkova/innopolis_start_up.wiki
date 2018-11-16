## Немного об GrantedAuthority ("экшенах")

В момент авторизации в `AuthUserDetailsService`, когда создается спринговский юзер `WebUserDetails` ( реализует интерфейс `UserDetails`)
1) мы запрашиваем в БД список экшенов для роли текущего пользователя из таблицы **role_actions**
<table border="0" style="border-collapse:collapse">
<tr><th>role</th><th>action</th></tr>
<tr><td>admin</td><td>USER_DASHBOARD_VIEW</td></tr>
<tr><td>admin</td><td>USER_PROFILE_VIEW</td></tr>
<tr><td>admin</td><td>USER_LIST_VIEW</td></tr>
<tr><td>user</td><td>USER_PROFILE_VIEW</td></tr>
<tr><td>user</td><td>USER_DASHBOARD_VIEW</td></tr></table>

2) затем для полученного списка (например для admin `USER_DASHBOARD_VIEW, USER_PROFILE_VIEW, USER_LIST_VIEW`) создаем коллекцию `GrantedAuthority` - это перечень прав, доступных пользователю
3) отдаем его в конструктор `WebUserDetails`
4) теперь спринг знает все `GrantedAuthority` доступных авторизованному пользователю (их еще можем называть **экшены** или **права пользователя**)

## Атрибут Secured

Теперь когда спринг знает все права пользователя, мы можем использовать атрибут `@Secured`, благодаря которому проверка прав происходит автоматически.

Этот атрибут можно ставить над классом

```
@Secured(Actions.USER_LIST_VIEW)
@Controller
public class UsersListController
```

или методом
```
@Secured(Actions.USER_LIST_VIEW)
List<User> getUsersList();
```

Если пользователь не имеет нужных экшенов (`GrantedAuthority`) то спринг выдаст ошибку доступа 403

### Проверка `GrantedAuthority` в jsp и tags
Для этого нужно подключить TagLib

`<%@ taglib prefix="sec" uri="http://www.springframework.org/security/tags" %>`

Теперь проверку на экшены можно использовать в jsp, например

```
   <sec:authorize access="hasAuthority(T(ru.innopolis.stc12.security.Actions).USER_PROFILE_VIEW)">
       <li class="nav-item">
           <a class="nav-link" href="/userpage">Профиль <span class="sr-only">Профиль</span></a>
       </li>
   </sec:authorize>
```