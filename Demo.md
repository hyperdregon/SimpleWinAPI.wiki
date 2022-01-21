This is a demo project. It shouldn't be any resource to learn this "library". To learn it, use the API Docs.

```
#include <stdio.h>
#include <stdlib.h>
#include <swapi.h>

HWND hwnd;
HWND textfield;

void openfile(){
    swapi_createfilepopup(hwnd, 100, "Text files\0.TXT\0");
    char *ofilename = swapi_showfilepopup(0);
    if(ofilename != NULL && strcmp(ofilename, "") != 0){
        char *filename = (char *) malloc(sizeof(char)*(strlen(ofilename)+6));
        strcpy(filename, ofilename);
        free(ofilename);
        char *ofilecontent = (char *) malloc(sizeof(char)*1000);
        FILE *f = fopen(filename, "r");
        for(int i = 0; getc(f) != EOF; i++){
            fseek(f, -1, SEEK_CUR);
            ofilecontent[i] = getc(f);
        }
        fclose(f);
        free(filename);
        char *filecontent = (char *) malloc(sizeof(char)*(strlen(ofilename)+1));
        strcpy(filecontent, ofilecontent);
        free(ofilecontent);
        swapi_settxtfldtext(textfield, filecontent);
    }
}

void savefile(){
    LPTSTR text = swapi_gettxtfldtext(textfield, 1000);
    swapi_createfilepopup(hwnd, 100, "Text files\0.TXT\0");
    char *ofilename = swapi_showfilepopup(1);
    if(ofilename != NULL && strcmp(ofilename, "") != 0){
        char *filename = (char *) malloc(sizeof(char)*(strlen(ofilename)+6));
        strcpy(filename, ofilename);
        strcat(filename, ".txt");
        free(ofilename);
        FILE *f = fopen(filename, "w");
        fprintf(f, "%s", text);
        fclose(f);
        free(filename);
    }
}

int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow){
    swapi_init(hInstance, hPrevInstance, lpCmdLine, nCmdShow);
    hwnd = swapi_createwindow(L"My Window", 0, 0, 600, 600);
    swapi_addbutton(hwnd, "Open File", 20, 20, 100, 40);
    HWND openfilebtn = swapi_showbutton();
    swapi_addbtnevent(openfilebtn, &openfile);
    swapi_addbutton(hwnd, "Save File", 130, 20, 100, 40);
    HWND savefilebtn = swapi_showbutton();
    swapi_addbtnevent(savefilebtn, &savefile);
    swapi_addtextfield(hwnd, NULL, 20, 70, 410, 200);
    textfield = swapi_showtextfield();
    swapi_showwindow();
}   
```

To compile it, refer to the "Start" wiki page.