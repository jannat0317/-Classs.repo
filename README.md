#include<iostream>
using namespace std;

int main()
{
	//3d array declaration
	 int matrix[2][2][3];
	 cout<<"enter numbers for 3 d array or matrix:";
	 //input loop for 3d array
	 int i,j,k;
	 for(i=0;i<2;i++)
	 {
	 	for(j=0;j<2;j++)
	 	{
		 for(k=0;k<3;k++)
	 	{
	 		cin>>matrix[i][j][k];
		 }
		 cout<<endl;
		 }
		 cout<<endl;
	 }
	 //output loop
	 	cout<<"3d array matrix";
	 for(i=0;i<2;i++)
	 {
	 	for(j=0;j<2;j++)
	 	{
		 for(k=0;k<3;k++)
	 	{
	 		cout<<matrix[i][j][k];
		 }
		 cout<<endl;
		 }
		 cout<<endl;
       }
}
