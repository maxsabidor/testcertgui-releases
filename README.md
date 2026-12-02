# TestCertGUI

Портативное приложение для выпуска тестовых сертификатов КриптоПро.
Поддерживает пакетный импорт и экспорт сертификатов с закрытыми ключами в PFX/P12.
В этом публичном репозитории размещаются только дистрибутивы и инструкции.

**[Скачать последнюю версию](https://github.com/maxsabidor/testcertgui-releases/releases/latest)**

| Платформа | Архив версии 1.1.0 |
|---|---|
| Windows x86_64 | [ZIP](https://github.com/maxsabidor/testcertgui-releases/releases/download/v1.1.0/testcertgui-1.1.0-windows-x86_64.zip) |
| Linux x86_64 | [tar.gz](https://github.com/maxsabidor/testcertgui-releases/releases/download/v1.1.0/testcertgui-1.1.0-linux-x86_64.tar.gz) |
| macOS Intel | [tar.gz](https://github.com/maxsabidor/testcertgui-releases/releases/download/v1.1.0/testcertgui-1.1.0-macos-x86_64.tar.gz) |
| macOS Apple Silicon | [tar.gz](https://github.com/maxsabidor/testcertgui-releases/releases/download/v1.1.0/testcertgui-1.1.0-macos-arm64.tar.gz) |

## Запуск

Распакуйте архив целиком в удобную папку:

- Windows: откройте `TestCertGUI\TestCertGUI.exe`.
- Linux: запустите `TestCertGUI/TestCertGUI`.
- macOS: откройте `TestCertGUI.app`.

Установочных скриптов нет. Python и Tcl/Tk входят в пакет. Для переноса
приложения копируйте всю распакованную папку.

## Требования

- КриптоПро CSP 5 и его штатные инструменты для вашей ОС устанавливаются отдельно.
- Поддерживаются ключи ГОСТ 2012 / 256 и ГОСТ 2012 / 512.
- Локальная Linux-сборка проверена на Debian 12: glibc 2.36 или новее и графическое окружение.
- macOS: отдельные пакеты Intel и Apple Silicon, без подписи Developer ID и нотариализации.
- Для поиска организаций через DaData задайте `DADATA_API_KEY` в окружении.

Программа создаёт тестовые сертификаты через тестовый УЦ КриптоПро.
Данные сертификата отправляются УЦ в составе запроса. Для тестов используйте
тестовые данные. Приложение проверяет CSP перед выпуском и предлагает настройку
доверия к тестовому УЦ с отдельным подтверждением.

## Проверка загрузки

Суммы всех архивов опубликованы в `SHA256SUMS`, для каждого архива есть `.sha256`.
В PowerShell: `Get-FileHash <архив> -Algorithm SHA256`.
В Linux: `sha256sum -c SHA256SUMS`. В macOS: `shasum -a 256 -c SHA256SUMS`.
При проверке всех сумм скачайте все перечисленные архивы в одну папку.

Windows и Linux собраны локально; macOS — на нативных раннерах GitHub Actions.
Сведения о версии, исходном коммите и проверках находятся в `build-info.json` релиза.
