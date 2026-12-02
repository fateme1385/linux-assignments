## چالش هفته: Mini-Shell اختصاصی

**هدف:** نوشتن یک برنامه C که رفتار bash را به‌صورت مینیاتوری شبیه‌سازی کند.

### الگوریتم

۱. ایجاد حلقه `while(1)`
۲. چاپ `myshell>` و گرفتن دستور کاربر
۳. فراخوانی `fork()`
۴. اجرای دستور در فرزند با `execvp()`
۵. انتظار والد با `wait()` تا پایان دستور
۶. بازگشت به ابتدای حلقه

### کد (`myshell.c`)

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/wait.h>

#define MAX_LINE 1024
#define MAX_ARGS 64

int main() {
    char line[MAX_LINE];
    char *args[MAX_ARGS];

    while (1) {
        printf("myshell> ");
        fflush(stdout);

        if (fgets(line, sizeof(line), stdin) == NULL) {
            printf("\n");
            break;
        }

        line[strcspn(line, "\n")] = '\0';

        int i = 0;
        char *token = strtok(line, " ");
        while (token != NULL && i < MAX_ARGS - 1) {
            args[i++] = token;
            token = strtok(NULL, " ");
        }
        args[i] = NULL;

        if (args[0] == NULL) continue;
        if (strcmp(args[0], "exit") == 0) break;

        pid_t pid = fork();

        if (pid < 0) {
            perror("fork failed");
        } else if (pid == 0) {
            execvp(args[0], args);
            perror("execvp failed");
            exit(1);
        } else {
            wait(NULL);
        }
    }

    return 0;
}
```

### کامپایل و اجرا

```bash
mkdir -p ~/projects/minishell
cd ~/projects/minishell
nano myshell.c
gcc -Wall myshell.c -o myshell
./myshell
```

کامپایل بدون هیچ خطا یا هشداری انجام شد.

### تست

دستورات زیر داخل خود `myshell` اجرا شدند:

```text
myshell> ls -l
total 24
-rwxr-xr-x 1 hp hp 16560 Dec  2 08:16 myshell
-rw-r--r-- 1 hp hp  1026 Dec  2 08:15 myshell.c
myshell> echo hello
hello
myshell> pwd
/home/hp/projects/minishell
myshell> abcdef
execvp failed: No such file or directory
myshell> exit
```

**نتیجه تست‌ها:**
- `ls -l`، `echo hello` و `pwd` در فرایند فرزند با `execvp` اجرا شدند و خروجی عادی دادند.
- `abcdef` دستور معتبری نیست. `execvp` شکست خورد و پیام خطا چاپ شد، ولی شل بسته نشد و دوباره `myshell>` را نشان داد.
- `exit` شل را تمیز بست و به bash برگرداند.

### توضیح کد

- `while (1)` شل را دائماً در حال اجرا نگه می‌دارد تا کاربر دستور بعدی را وارد کند.
- `fgets` یک خط ورودی را می‌خواند و `strtok` آن را به دستور و آرگومان‌ها می‌شکند (مثلاً `ls -l` ← `"ls"` و `"-l"`).
- آرایه آرگومان‌ها باید با `NULL` تمام شود، چون `execvp` پایان آن را با `NULL` تشخیص می‌دهد.
- `fork()` فرایند را کپی می‌کند: در فرزند مقدار `0` و در والد PID فرزند برمی‌گرداند.
- `execvp()` کد فرزند را با برنامه‌ی دستور جایگزین می‌کند. اگر موفق باشد، خطوط بعد از آن اجرا نمی‌شوند و فقط در صورت خطا به `perror` می‌رسد.
- `wait(NULL)` باعث می‌شود والد تا پایان دستور صبر کند و بعد به ابتدای حلقه برگردد.
- دستور `exit` را خود شل با `strcmp` پردازش می‌کند، چون دستور داخلی (built-in) است و برنامه‌ی جدا ندارد.

### محدودیت‌ها

این شل ساده است و pipe (`|`)، redirect (`>`) و نقل‌قول را پشتیبانی نمی‌کند.
