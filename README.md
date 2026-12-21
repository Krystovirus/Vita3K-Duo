# Vita3K Duo Stable · Android ARM64

**[English](#english) · [Русский](#русский)**

[**Download Stable APK · Скачать APK Stable**](https://github.com/Krystovirus/Vita3K-Duo/releases/latest)  ·  [All releases · Все версии](https://github.com/Krystovirus/Vita3K-Duo/releases)

## English

Vita3K Duo is an unofficial build of [Vita3K](https://github.com/Vita3K/Vita3K) for dual-screen Android handhelds such as the Retroid Pocket Duo. Play on the main screen and use the second screen as the PS Vita rear touchpad. Both touch surfaces work at the same time.

### Install Stable

1. Open the [latest release](https://github.com/Krystovirus/Vita3K-Duo/releases/latest) and download the file ending in `-arm64.apk` under **Assets**. Open it on your device and confirm installation in Android. Follow the [Vita3K setup guide](https://vita3k.org/quickstart) on first launch. Games and firmware are not included.
2. **Moving from 4707, Folders or 4710.1?** Stable starts at 4710.2 and installs alongside the older apps. Keep your previous installation and use a separate data folder until you have checked your games and saves. Games, settings and saves do not transfer automatically.

### Play and import games

| Feature | How to use it |
| --- | --- |
| Rear Touch | Enable the second display in Android. Duo activates the textured panel automatically on a supported screen and tracks up to two fingers. The main screen still handles front touch. |
| Display settings | In the overlay settings, toggle **Use external display as Rear Touch**. Duo remembers your choice. If the panel does not appear, check that Android treats the screen as a separate display. Mirroring alone will not work. |
| Back | Press once or swipe back to pause and open quick settings. Press again within 450 ms to exit to the game list. Press later to close the menu and resume. |
| Folder import | Select the parent folder containing `app`, `patch` and `addcont`. Duo installs the game, update and DLC in that order. For *Uncharted Golden Abyss* (PCSF00001), Duo creates one temporary ZIP per component. Allow at least 8 GB of free space. |

### Update from the app

Open the game list menu and choose **Check for Duo updates**. When an update is available, save your progress, back up important saves and select **Download and install**. Android may ask you to allow installation from this source. Confirm the update in Android.

Startup checks are optional. They request the latest Stable release information from GitHub. Downloads start only when you choose. Duo checks the source, size, SHA-256, package, version and signing certificate. If a check fails, keep the installed version and retry later. You can also download the signed APK from [Releases](https://github.com/Krystovirus/Vita3K-Duo/releases). The official Vita3K `android-latest.apk` cannot update Duo.

[Verify the signing certificate](#verification--проверка) · [Report a problem](https://github.com/Krystovirus/Vita3K-Duo/issues)

<details>
<summary><strong>Maintainers · Build, test and publish a Duo update</strong></summary>

1. Open [Update Duo from Vita3K master](https://github.com/Krystovirus/Vita3K-Duo/actions/workflows/update-duo.yml) and choose **Run workflow** on `main`. A blank `revision` selects 2 for core 4710 or 1 for a new core. For another release on the same core, choose a higher revision from 1 to 99. Select `check_only` to test without building an APK.
2. Read **Summary** for the exact upstream commit and changes. If protected files changed, patches conflict or tests fail, review and port the changes manually before retrying. The published release stays intact.
3. Test `candidate.apk` on a separate device without Stable. It has the same package ID and a temporary signature. Keep your working Stable installation. Check game launch, Back and swipe gestures, both touch surfaces, reconnecting the second screen, gyro, buttons, folder imports and save loading.
4. Open [Publish Duo Stable](https://github.com/Krystovirus/Vita3K-Duo/actions/workflows/publish-duo.yml). Enter the successful run ID, the candidate APK SHA-256 from **Summary**, and release notes in both English and Russian. A separate job verifies the version, signs the APK, checks the certificate, publishes a new release and verifies its downloads. The build job has no access to the Stable signing key.
5. If a release needs a fix, publish a corrected build with a higher version code. Each Stable release includes `SHA256SUMS` and a full patch for the linked Vita3K commit. In a clean checkout of that commit, run `git apply --check <patch-file>` followed by `git apply <patch-file>`, substituting the actual filename. See the [build workflow](.github/workflows/update-duo.yml).

</details>

---

## Русский

Vita3K Duo — неофициальная сборка [Vita3K](https://github.com/Vita3K/Vita3K) для двухэкранных Android-консолей, включая Retroid Pocket Duo. Играйте на основном экране и используйте второй как заднюю сенсорную панель PS Vita. Обе панели работают одновременно.

### Установка Stable

1. Откройте [последний релиз](https://github.com/Krystovirus/Vita3K-Duo/releases/latest) и в разделе **Assets** скачайте файл с окончанием `-arm64.apk`. Откройте его на консоли и подтвердите установку в Android. При первом запуске пройдите [настройку Vita3K](https://vita3k.org/quickstart). Игры и прошивка в комплект не входят.
2. **Переходите с 4707, Folders или 4710.1?** Канал Stable начинается с 4710.2. Приложение устанавливается рядом со старыми версиями. Оставьте прежнюю установку и выберите отдельную папку данных, пока не проверите игры и сохранения. Игры, настройки и сохранения автоматически не переносятся.

### Управление и установка игр

| Функция | Как пользоваться |
| --- | --- |
| Задняя панель | Включите второй дисплей в Android. На подходящем экране Duo автоматически покажет рельефную панель с поддержкой двух касаний. Основной экран продолжит принимать касания передней панели. |
| Настройка дисплея | В настройках экранного управления включите или отключите **«Второй экран как задняя сенсорная панель»**. Duo запомнит выбор. Если панель не появилась, убедитесь, что Android видит отдельный дисплей. Одного зеркалирования недостаточно. |
| «Назад» | Одно нажатие или свайп ставит игру на паузу и открывает быстрые настройки. Повтор в течение 450 мс возвращает к списку игр. Если нажать позже, меню закроется и игра продолжится. |
| Импорт папок | Выберите общую папку с `app`, `patch` и `addcont`. Duo установит игру, обновление и DLC по очереди. Для *Uncharted Golden Abyss* (PCSF00001) приложение создаёт по одному временному ZIP на каждый компонент. Желательно от 8 ГБ свободного места. |

### Обновление из приложения

В меню списка игр выберите **«Проверить обновления Duo»**. Если доступна новая версия, сохраните прогресс, сделайте копию важных сохранений и нажмите **«Скачать и установить»**. Android может запросить разрешение на установку из этого источника. Подтвердите обновление в Android.

Проверку при запуске можно отключить в настройках. Она запрашивает у GitHub сведения о последней версии Stable. Загрузку запускаете вы. Duo проверяет источник, размер APK, SHA-256, пакет, версию и сертификат подписи. При ошибке оставьте установленную версию и повторите попытку позже. Подписанный APK также доступен в [релизах](https://github.com/Krystovirus/Vita3K-Duo/releases). Официальный `android-latest.apk` от Vita3K не обновляет Duo.

[Проверить сертификат подписи](#verification--проверка) · [Сообщить о проблеме](https://github.com/Krystovirus/Vita3K-Duo/issues)

<details>
<summary><strong>Для разработчиков · Сборка, проверка и выпуск обновления Duo</strong></summary>

1. Откройте [сборку из основной ветки Vita3K](https://github.com/Krystovirus/Vita3K-Duo/actions/workflows/update-duo.yml) и нажмите **Run workflow** на ветке `main`. Пустое поле `revision` задаёт 2 для ядра 4710 и 1 для нового ядра. Для следующего выпуска на том же ядре выберите больший номер от 1 до 99. Флажок `check_only` запускает проверки без сборки APK.
2. В разделе **Summary** проверьте точный коммит Vita3K и список изменений. Если изменились защищённые файлы, возник конфликт патчей или тесты не прошли, разберите изменения и перенесите их вручную. Опубликованный релиз остаётся доступен.
3. Проверьте `candidate.apk` на отдельном устройстве без Stable. У кандидата тот же идентификатор пакета и временная подпись. Сохраните рабочую установку Stable. Проверьте запуск игры, кнопку и жест «Назад», оба сенсора, переподключение экрана, гироскоп, кнопки, импорт папок и загрузку сохранения.
4. В форме [выпуска Duo Stable](https://github.com/Krystovirus/Vita3K-Duo/actions/workflows/publish-duo.yml) укажите номер успешного запуска, SHA-256 тестового APK из **Summary** и описания изменений на английском и русском. Отдельное задание проверит версию, подпишет APK, сверит сертификат, создаст релиз и проверит опубликованные файлы. Сборка исходников не получает ключ подписи Stable.
5. Если в релизе обнаружилась ошибка, соберите исправленную версию с большим кодом версии. К релизу Stable прилагаются `SHA256SUMS` и полный патч к указанному коммиту Vita3K. В чистой копии этого коммита выполните `git apply --check <файл-патча>` и `git apply <файл-патча>`, подставив имя файла. Подробности есть в [сценарии сборки](.github/workflows/update-duo.yml).

</details>

## Verification · Проверка

**Stable package · Пакет Stable** — `org.vita3k.emulator.duo.stable`

**Signing certificate · Сертификат подписи (SHA-256)**

```text
8D0D3E5B228DA8D02A80CA2DF14619C895CB0B2405EC1F7D2EFC6A146491532C
```

Compare the APK checksum with `SHA256SUMS` in the same release. The certificate fingerprint above identifies the signer across versions.

Сверяйте контрольную сумму APK с файлом `SHA256SUMS` из того же релиза. Отпечаток сертификата выше позволяет проверить, что разные версии подписаны одним ключом.
