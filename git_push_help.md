1. Клонируйте свой репозиторий на компьютер и перейдите в его папку:
```bash
git clone https://github.com
cd ВАШ_РЕПОЗИТОРИЙ
```
2. Добавьте репозиторий как удаленный источник (upstream):
```bash
git remote add upstream https://github.com
```
3. Скачайте актуальные изменения из репозитория без автоматического слияния:
```bash
git fetch upstream
```
4. Скопируйте содержимое папки из ветки main репозитория в вашу текущую ветку:
```bash
git checkout upstream/main -- Имя Папки
```
5. Зафиксируйте изменения и отправьте их в свой профиль на GitHub:
```bash
git commit -m ""
git push origin main
```
