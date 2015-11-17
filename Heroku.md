Heroku - это платформа для размещения BackEnd-а. По сути все есть в хелпе на их сайте https://www.heroku.com/

После регистрации доступен dashboard, где реально видны твои приложения, и ты ими можешь управлять.
Использовалось https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction.

Принцип прост, необходимо нужный код (приложения) положить на удаленный репозиторий heroku и далее уже сама платформа своими внутренними механизмами сделает deploy этого приложения и стартанет его.
В качестве репозитория можно выбрать GitHub, что и было сделано https://github.com/kspetrov/volleystat-heroku.


После запуска gulp необходимый код приложения для heroku будет размещен в папке dist. Все, что останется, это связать эту папку с репозиторием на GitHub и передать туда.

Далее в аккаунте heroku в управлении приложением просто нужно указать, что для деплоя используем этот репозиторий.
Можно настроить автодеплой. Это когда после коммита сразу автоматом будет передеплой приложения.


Если что то пошло не так, то можно посмотреть логи запуска приложения на стороне heroku, для этого необходимо в консоле дать команду heroku logs -a appname.

Чтобы стартануть web после деплоя используюется web dyno (https://devcenter.heroku.com/articles/dynos). Если веб не стартует пробуем это "*You need to scale your web dyno up from 0 to 1. You don't have one running at the moment. To do this go to heroku.com, click on your app, drag web dyno to one and click 'apply changes'!*"
