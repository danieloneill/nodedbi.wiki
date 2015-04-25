# Apr 25, 2015

Interesting results comparing performance between _nodedbi_ and the pure javascript _mysql_ addons with nodejs:

**Connect, query, close:**

`Libdbi average: 108.11ms, 100 queries.`

`Mysql average: 127.94ms, 100 queries.`

What surprised me was how SMALL the difference is here, so I reran the benchmark with different parameters:

**Query on persistent connection:**

`Libdbi average: 106.82ms, 100 queries.`

`Mysql average: 121.08ms, 100 queries.`

Small difference, but the real strength of Nodejs is the ability to do things asynchronously. Let's see how long it takes with 5 simultaneous requests:

**Query on persistent connection, 5 at a time:**

`Libdbi average: 109.54ms, 100 queries.`

`Mysql average: 604.7019230769231ms, 100 queries.`

Alright... what happened there? I sincerely expected the libdbi implementation to get trounced since it isn't designed for asynchronous operation. Maybe it'll do better in an async.parallel() block, the same I used for libdbi. (I also added a little more information):

**Query on persistent connection, 5 at a time, async::parallel wrapped:**

`Libdbi average: 107.42ms, 100 queries. Fastest 105ms, slowest 111ms`

`Mysql average: 6281.4ms, 100 queries. Fastest 179ms, slowest 12345ms`

Still, not fair. Nodedbi doesn't actually gather any results! Alright, let's grab all the results this time and pack them into a row variable:

**Query and results on persistent connection, 5 at a time, async::parallel wrapped:**

`Libdbi average: 154.79ms, 100 queries. Fastest 145ms, slowest 165ms`

`Mysql average: 6235.26ms, 100 queries. Fastest 168ms, slowest 12300ms`


So that's the result.

If you're curious the query used was "`SELECT * FROM products`" on a table with 2521 rows and 35 columns. The same query and database was used for both modules compared.﻿