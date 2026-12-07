//problem-https://codeforces.com/problemset/problem/581/D

#include <iostream>
#include <algorithm>
using namespace std;

int main() {
int w[3], h[3];
char id[3] = {'A', 'B', 'C'};
int area = 0;

for (int i = 0; i < 3; i++) {
cin >> w[i] >> h[i];
area += w[i] * h[i];
}

int n = 1;
while (n * n < area) n++;
if (n * n != area) {
cout << -1 << "\n";
return 0;
}

for (int a = 0; a < 3; a++) {
for (int b = 0; b < 3; b++) {
for (int c = 0; c < 3; c++) {
if (a == b || b == c || a == c) continue;

for (int r1 = 0; r1 < 2; r1++) {
for (int r2 = 0; r2 < 2; r2++) {
for (int r3 = 0; r3 < 2; r3++) {
int w1 = w[a], h1 = h[a];
int w2 = w[b], h2 = h[b];
int w3 = w[c], h3 = h[c];

if (r1) swap(w1, h1);
if (r2) swap(w2, h2);
if (r3) swap(w3, h3);

if (w1 == n && w2 == n && w3 == n && h1 + h2 + h3 == n) {
cout << n << "\n";
for (int i = 0; i < h1; i++) cout << string(n, id[a]) << "\n";
for (int i = 0; i < h2; i++) cout << string(n, id[b]) << "\n";
for (int i = 0; i < h3; i++) cout << string(n, id[c]) << "\n";
return 0;
}

if (w1 == n && w2 + w3 == n && h2 == h3 && h1 + h2 == n) {
cout << n << "\n";
for (int i = 0; i < h1; i++) cout << string(n, id[a]) << "\n";
for (int i = 0; i < h2; i++) {
cout << string(w2, id[b]) << string(w3, id[c]) << "\n";
}
return 0;}}}}}}}
cout << -1 << "\n";
return 0;
}
