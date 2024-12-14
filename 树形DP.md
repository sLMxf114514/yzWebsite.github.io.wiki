# 树形 DP
## 含义&分类
树形 DP，顾名思义，在树形结构上的 DP 问题。

按照题目可将树形 DP 分为两类：

第一类：兄弟子树之间无数量依赖关系的 DP。

第二类：兄弟子树之间有数量依赖关系的 DP（实际上就是树上 背包）。

## 第一类树形 DP 超详解
### 例题①：[P1122](/problem/P1122)
#### 简要题意：
给定 $n$ 个点，$n-1$ 条边的树，点权为 $val_i$，求删一些边后，剩下的子树的最大权值和。

#### 分析
这道题适合刚学的同学们当作模版题去理解。首先先从这道题需要用到的算法入手。由题面可知，本题中小的子树可以向大的子树转移，且无后效性，可以考虑树形 DP。

DP 四步法——状态、答案、状态转移方程和初始状态。

#### First step：状态
$dp_i$ 表示以 $i$ 为根结点的子树的最大权值和。

这种状态的定义方式几乎贯穿整个树形 DP。

#### Second step：答案
$dp_i$ 取最大值。

#### Third step：状态转移方程
由于可以把根结点以下的部分全删了也可以不删，所以要对答案取最大值（因为一个结点可能有多个子结点）。

枚举当前结点 $cur$ 的每一个子结点 $nxt$，深搜。

$dp_{cur}=\max(dp_{cur},dp_{cur}+dp_{nxt})$

#### Fourth step：初始状态
$dp_i=val_i$。

#### 注意事项
先递归，再转移。

#### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n, dp[16005], ans=LONG_LONG_MIN, a[16005];
vector<int> nbr[16005];
void dfs(int cur, int fa)
{
	dp[cur]=a[cur];
	for(int nxt:nbr[cur])
	{
		if(nxt==fa)
		{
			continue;
		}
		dfs(nxt,cur);
		dp[cur]=max(dp[cur],dp[cur]+dp[nxt]);
	}
	ans=max(ans,dp[cur]);
}
signed main()
{
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
	}	
	for(int i=1;i<n;i++)
	{
		int x, y;
		cin>>x>>y;
		nbr[x].push_back(y);
		nbr[y].push_back(x);
	}
	dfs(1,0);
	cout<<ans;
}
```

### 练习题①——[P1352](/problem/P1352)
#### 简要题意：
给定一棵带点权的有根树，父节点选了，子结点就不能选，求如何选取结点使权值和最大。

#### First step：状态
$dp_{i,0/1}$ 表示以 $i$ 为根结点的子树，且 $i$ 选或不选的最大权值和。

#### Second step：答案
$\max(dp_{root,0},dp_{root,1})$。

#### Third step 状态转移方程
$dp_{cur,0}+=\max(dp_{nxt,0},dp_{nxt,1})$

$dp_{cur,1}+=dp_{nxt,0}$

#### Fourth step：初始状态
$dp_{cur,1}=a_{cur}$。

## 第二类树形 DP
### 例题①——[P2015](/problem/P2015)
#### First step：状态
$dp_{i,j}$ 表示以 $i$ 为根的子树保留 $j$ 条边的最大权值和。

#### Second step：答案
$dp_{1,q}$。

#### Third step：状态转移方程
```
    for(auto i:nbr[cur])
    {
        int nxt=i.y, w=i.val;
        if(nxt==fa)
        {
            continue;
        }
        sum+=dfs(nxt,cur)+1;
        for(int v=q;v>-1;v--)
        {
            for(int k=0;k<v;k++)
            {
                dp[cur][v]=max(dp[cur][v],dp[cur][v-k-1]+dp[nxt][k]+w);
            }
        }
    }
```