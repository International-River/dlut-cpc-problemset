一个很经典的结论是，如果某个十进制数是 $9$ 的倍数，则其各位的和也是 $9$ 的倍数。既然任意子段都不能为 $9$ 的倍数，则合法的串的各个前缀和模 $9$ 均不为 $0$ 且各不相同，也就是说合法串的长度至多为 $8$ 。

显然应该是个状态压缩 DP，关键的两维分别是所有已经出现过的前缀和的集合以及最后一个前缀和的值，两维大小分别为 $256$ 与 $8$。为了方便，我直接定义 ${\rm{dp}}[m][p]$ 为出现过的前缀和的集合为 $m$ 且最后一个前缀和为 $p$ 的最长的字符串。对输入中的每一个字符都进行一轮 DP，单轮 DP 复杂度 $256 \times 8 = 2048$，如果对所有的 $n$ 个字符都操作一遍会超时。

字符 $0$ 和字符 $9$ 完全没用。注意到每个字符出现 $8$ 次以上时就不再有用了，因为非 $3$ 和 $6$ 的字符出现 $8$ 次就可以直接产生一个长度为 $8$ 的合法串，$3$ 和 $6$ 在合法串中的出现次数更是不能超过 $2$ 次。于是复杂度降低到了单测 $64 \times 2048 \approx 1.3 \times 10^5$，共 $1000$ 个多测，该做法没问题。事实上有更优复杂度的做法，不过我觉得现在的这个做法写起来比较容易。

DP 转移式子显然。因为合法的前缀和为 $1 \sim 8$，我们将下标平移到 $0$ 处。DP 结束得到最优字符串之后在原字符串中遍历一遍找到该子序列即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
#define all(x) (x).begin(),(x).end()
typedef long long i64;
typedef pair<int, int> pii;

void solve() {
    string s; cin >> s >> s;
    vector dp(256, vector(8, string()));
    int cnt[10] = {};
    for(char ch : s) {
        if(ch == '0' || ch == '9') continue;
        int c = ch - '0';
        if(++cnt[c] >= 9) continue;
        for(int mask = 255; mask >= 0; mask--) {
            for(int pre = 7; pre >= 0; pre--) {
                if(dp[mask][pre].empty()) continue;
                int new_pre = (pre + 1 + c) % 9;
                if(new_pre-- == 0) continue;
                int new_mask = mask | (1 << new_pre);
                if(new_mask == mask) continue;
                if(dp[new_mask][new_pre].length() < dp[mask][pre].length() + 1) {
                    dp[new_mask][new_pre] = dp[mask][pre] + ch;
                }
            }
        }
        if(dp[1 << (c - 1)][c - 1].empty()) {
            dp[1 << (c - 1)][c - 1] += ch;
        }
    }
    string ans;
    for(auto &v : dp) {
        for(auto &x : v) {
            if(ans.length() < x.length()) ans = x;
        }
    }
    cout << ans.length();
    for(int i = 0, p = 0; i < s.length() && p < ans.length(); i++) {
        if(ans[p] == s[i]) {
            cout << " " << i + 1;
            p += 1;
        }
    }
    cout << endl;
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int T; cin >> T;
    while(T--) solve();
    return 0;
}
```
