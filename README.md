# C-checkarmstrong
#include&lt;iostream> using namespace std; int main(){int n,t,r,s=0;cin>>n;t=n;while(n){r=n%10;s+=r*r*r;n/=10;}cout&lt;&lt;(s==t?"Yes":"No");}
