Welcome to the imad-app wiki!
#include<graphics.h>
#include<conio.h>
void main()
{
int gd=0,gm;
initgraph(&gd,&gm,"");
line(0,160,480,160);
line(0,320,480,320);
line(160,0,160,480);
line(320,0,320,480);
getch();
closegraph();
}