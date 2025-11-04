# transpose-of-2-D-matrix.c
// transpose of 2-D matrix.
#include <stdio.h>

int main() {
    int i,j,a[2][3],c[2][3];
    printf("enter elements=");
    for(i=0;i<2;i++)
     for(j=0;j<3;j++)
      scanf("%d",&a[i][j]);
     
     for(i=0;i<2;i++)
      for(j=0;j<3;j++)
       c[j][i]=a[i][j];
       
     for(i=0;i<3;i++){
      for(j=0;j<2;j++)
      printf("%d",c[i][j]);
      printf("\n");
     }
    return 0;
}
