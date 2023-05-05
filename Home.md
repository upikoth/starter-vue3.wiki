# Starter-Vue 3

Что содержит:
+ линтеры
+ ionicframework
+ сборка под мобильные устройства

## Шаги создания нового проекта

+ клонируем, удаляем git и снова его инициализируем
+ создаем новый репозиторий в github
+ Settings -> General. Automatically delete head branches (настраиваем автоудаление веток после слияния)
+ starter-vue3 заменить на новое имя приложения
+ @upikoth/starter-docs убрать, заменить на новый репозиторий с документацией
+ добавить env.local файл с корректными env переменными
+ указать env переменные в настройках проекта (VITE_API_URL заменить на новый)
+ export UPIKOTH_PACKAGES_READ= zsh.rc.
+ коммитим и пушим в новый репозиторий

## Env переменные

+ UPIKOTH_PACKAGES_READ значение переменной - токен в настройках аккаунта github, который позволяет только читать пакеты.
+ SSH_HOST хост, куда будет деплоиться приложение
+ SSH_PORT порт, куда будет деплоиться приложение
+ SSH_PRIVATE_KEY ключ для подключения к серверу по ssh
+ APP_SERVER_PATH папка, в которую деплоиться приложение
+ VITE_API_URL baseUrl api приложения

## Сборка приложения под android

Пока что буду собирать через android studio.

Build -> Generate Signed bundle / APK

Создал ключ. (/android/key). Пароль - password.

Результат .apk файлы можно найти в /android/app/release/app-release.apk

Подробности можно найти [тут](https://github.com/upikoth/starter-vue3/issues/5)

## Сборка приложения под ios

Собирать приложение можно только на тестовые устройства, потому что у меня нет аккаунта разработчика apple.

Подробности можно найти [тут](https://github.com/upikoth/starter-vue3/issues/8)