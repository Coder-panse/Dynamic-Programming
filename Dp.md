Dynamic programing is an optimization technique used to reduce time of complex problem from exponential to polynomial time.
It is used where the smaller part are computed again and again.Then the result of the subproblem is store for further use.


-->How many subproblem's answer i need to rememeber ? --> only the unique subproblems.

-->Dp is all about memoization.

# Where to use DP.
-> 1. When we have repeating subproblem.(matlab agar humari subproblem ek baar compute ho chuki aur dubara hume same subproblem compute krna pade to vaha hum dp laga sakte h).
-> 2. Optimal Substructure (if We have optimal answer of smaller subproblem and using that we can find optimal answer of bigger subproblem ,if this exist then we have optimal substructure.)

# How to use DP.
1. Identify if DP can applied.
2. Identify No. of unique state.
3. Identify state (parameter) of subproblem.
4. update the solution.

# There are 2 ways to solve DP problem.
1. Top Down (where we can start with bigger subproblem and end with smaller subproblem)..geerally it is implemented using recursion).It is also know as memoization.
 # Fibonacci solution using Dp's top down way.
// vector<int>dp;
// int f(int n){
//     if(n==0 || n==1) return n;
//     if(dp[n]!= -1) return dp[n];
//     return dp[n]=f(n-1) + f(n-2);
// }

// int main() {
    int n;
    cin>>n;
    dp.clear();
    dp.resize(n+1,-1);
    cout<<f(n)<<endl;
    return 0;
} //
   
2. Bottom up (figure out order of preparation of subproblem) isme hume pehele se choti subproblem pata hona chahiye..it is iterative way .

# Fibonacci solution using Dp's bottom up way.

   vector<int>dp;
   int f(int n){
    dp[0]=0;
    dp[1]=1;
    for(int i=2;i<=n;i++){
        dp[i]=dp[i-1]+dp[i-2];
    }
    return dp[n];
}
int main() {
    int n;
    cin>>n;
    dp.clear();
    dp.resize(n+1,-1);
    cout<<f(n)<<endl;

    return 0;
}
