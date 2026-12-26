<div align="center">

<img width="100%" alt="Discord Games Simulator Banner" src="https://github.com/user-attachments/assets/231d9767-032d-49ed-971d-24a49c72fad0" />

# 🎮 Discord-Games-Simulator

**Экспериментальная имитация запуска 100 игр для получения значка «Универсал».**  
*Никакие игры скачивать и устанавливать не нужно!*

![Status](https://img.shields.io/badge/Discord_не_блокирует_аккаунт_за_софт-Проверено:_26.12.26-2ea44f?style=for-the-badge&logo=checkmarx&logoColor=white)



![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

<br>

[![Download Latest Release](https://img.shields.io/badge/📥_Скачать_архив-Последний_релиз-2ea44f?style=for-the-badge)](https://github.com/WinormanTeam/Discord-Games-Simulator/releases/latest)
[![Support Author](https://img.shields.io/badge/💖_Поддержать_автора-CloudTips-ff4b7d?style=for-the-badge)](https://pay.cloudtips.ru/p/2f65eeda)

<br>

<img width="369" height="242" alt="Simulator Preview" src="https://github.com/user-attachments/assets/920c07ab-7660-4d5f-8552-6c669f93e709" />

</div>

---

## ✨ Возможности

| Функция | Описание |
| :--- | :--- |
| 🎯 **100 игр в базе** | Имена исполняемых файлов берутся из публичного каталога Discord. |
| 🔒 **Без входа в аккаунт** | Не нужны пароль, токен или QR-код — скрипт **не заходит** в ваш аккаунт. |
| 💾 **Экономия места** | Игры не скачиваются: создаётся один exe-заглушка, остальные — жёсткие ссылки на него. |
| 📊 **Удобная панель** | Текущая игра, имя EXE, PID, таймер, прогресс, ETA и статус Discord. |
| 📝 **Логирование** | История прогонов в `simulator-data/history.csv`, технический журнал в `simulator-data/logs/`. |
| 🛑 **Умное завершение** | `Ctrl+C` в любой момент; при закрытии окна процессы завершатся по таймеру. |
| 🔁 **Дозапуск** | Флаг `-Resume` пропускает игры, которые уже успешно отработали. |
| 🌍 **Два языка** | Интерфейс на русском и английском (`-Language ru|en` или пункт `[L]` в меню). |
| 🔍 **Открытый код** | Весь исходный код — два `.ps1` файла, `.cmd`-лаунчер и C#-исходник заглушки. |

---

## ⚙️ Требования

| Компонент | Минимум | Зачем |
| :--- | :--- | :--- |
| Windows | 10 / 11 (x64) | WinForms и процессы Windows |
| Windows PowerShell | 5.1 (встроен в Windows) | Полный цикл и компиляция заглушки (в PowerShell 7 — только `-PrepareOnly` и каталог) |
| .NET Framework | 4.5+ | Компиляция exe-заглушки через `Add-Type` |
| Discord | Десктопное приложение | Веб-версия не видит локальные процессы |
| Сеть | Доступ к `discord.com` | Однократная загрузка каталога (дальше работает кэш) |
| Права | Обычный пользователь | Права администратора **не** требуются |

> [!NOTE]
> Скрипт **не работает** на Linux и macOS: он запускает Windows-приложения. В CI на Linux проверяются только модульные тесты.

> [!IMPORTANT]
> Компиляция exe-заглушки (`Add-Type -OutputType`) поддерживается **только в Windows PowerShell 5.1**. В PowerShell 7 эта команда недоступна, поэтому для работы используйте `Start.cmd` (он вызывает `powershell.exe`). В `pwsh 7` доступны только `-PrepareOnly` и просмотр каталога.

---

## 🚀 Как пользоваться

> [!IMPORTANT]
> Файлы `Start.cmd`, `Run-Simulator.ps1` и папка `lib` должны лежать рядом в одной папке!

1. **[Скачайте последний релиз](https://github.com/WinormanTeam/Discord-Games-Simulator/releases/latest)** и распакуйте архив в любую удобную папку.
2. **Откройте десктопный Discord** и убедитесь, что включено обнаружение игровой активности (*Настройки → Зарегистрированные игры*).
3. **Дважды кликните по `Start.cmd`**, выберите режим в меню и подтвердите запуск.
4. Дождитесь окончания прогона и **проверьте значок в Discord вручную** — зачёт не гарантирован.

### Режимы меню

| Пункт | Что делает | Длительность |
| :--- | :--- | :--- |
| `[1]` | Тест: 3 игры × 60 секунд | ~3 мин |
| `[2]` | Полный прогон: 100 игр × 120 секунд | ~3 ч 20 мин |
| `[3]` | Быстрый последовательный: 100 игр × 6 секунд | ~10 мин |
| `[4]` | Параллельный: все окна одновременно | ~2 мин |
| `[5]` | Только подготовка файлов, без запуска | секунды |
| `[L]` | Сменить язык интерфейса | — |

### Параметры командной строки

```powershell
.\Run-Simulator.ps1 -Count 3 -Seconds 60 -Force
.\Run-Simulator.ps1 -Count 100 -Seconds 6 -Resume -Force
.\Run-Simulator.ps1 -Parallel -Force
.\Run-Simulator.ps1 -PrepareOnly
.\Run-Simulator.ps1 -Menu -Language en
