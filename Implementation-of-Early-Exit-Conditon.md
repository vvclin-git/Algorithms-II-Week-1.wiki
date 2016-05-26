0526

tested with v = 23231 (baseball), w = 23302 (basketball) and the SAP is 22786 (ball)

**without early exit condition:**

number of visited nodes: 14
visited nodes: [22786, 23302, 48423, 23240, 38218, 23307, 81004, 42097,
21745, 72435, 38003, 57333, 60600, 23231]
length: 2 ancestor: 22786

comment: note that root (38003) was visited during BFS

**with early exit condition:**

number of visited nodes: 7
visited nodes: [42097, 22786, 72435, 23302, 23240, 23307, 23231]
length: 2 ancestor: 22786

comment: much fewer visited nodes, and root was not visited

conclusion: it seems like the implementation of early exit condition is
correct; implementation of algorithm is not the bottleneck of
performance.
