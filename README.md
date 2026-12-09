# Операційні системи

**Виконав:** Камінський Денис, група ІПЗ-41

## Лабораторна робота №1: Робота в командній оболонці GNU Bash
Навігація файловою системою, робота з файлами та каталогами, фільтри, конвеєри (`|`) та автоматизація через скрипт `setup.sh` у папці `lab-01/`.

## Лабораторна робота №2: Системні виклики у C (`open`, `read`, `write`, `close`, `lseek`)
Дослідження системних викликів роботи з файлами та обробки помилок (`errno`) у програмах `fd_demo.c` і `copy_file.c` у папці `lab-02/`.

### Компіляція та запуск `lab-02`
```bash
cd lab-02
gcc -Wall -Wextra -pedantic -o fd_demo fd_demo.c
./fd_demo
gcc -Wall -Wextra -pedantic -o copy_file copy_file.c
./copy_file notes.txt notes-copy.txt
cmp notes.txt notes-copy.txt

