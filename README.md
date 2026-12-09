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

# Операційні системи — Лабораторні роботи №3 та №4

**Виконав:** Камінський Денис, група ІПЗ-41

---

## Лабораторна робота №3: Керування життєвим циклом процесів у C/Linux

### Структура файлів (`lab-03/`)
* `lab-03/process_demo.c`
* `lab-03/worker_children.c`

### Код `lab-03/process_demo.c`
```c
#include <stdio.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    printf("Батько: pid=%d, ppid=%d\n", getpid(), getppid());
    fflush(NULL);

    pid_t pid = fork();
    if (pid == -1) {
        perror("fork");
        return 1;
    }

    if (pid == 0) {
        printf("Нащадок: pid=%d, ppid=%d\n", getpid(), getppid());
        fflush(NULL);
        execlp("echo", "echo", "Нащадок запустив команду echo", (char *)NULL);
        perror("execlp");
        _exit(127);
    }

    int status;
    if (waitpid(pid, &status, 0) == -1) {
        perror("waitpid");
        return 1;
    }

    if (WIFEXITED(status)) {
        printf("Батько: нащадок завершився з кодом %d\n", WEXITSTATUS(status));
    } else if (WIFSIGNALED(status)) {
        printf("Батько: нащадок завершився від сигналу %d\n", WTERMSIG(status));
    }
    return 0;
}
