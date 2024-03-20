How to restart the GraphQL Document Cache Processor

Ensure that processor has actually stuck
Under the DGraph cloud ( https://cloud.dgraph.io/_/explorer ) choose the right namespace and query the cursor.

https://cloud.dgraph.io/_/explorer

`query Cursors {`
  `queryCursor(first: 10, offset: 0) {`
    `id`
    `cursor`
  `}`


This query should return similar response:
![image](https://github.com/hypha-dao/dho-web-client/assets/65412/f4f97796-750b-4e26-aa70-c80bde5a3810)

Based on this response, current cursor is at block 36215565

Compare this block with number of current block ( on blockchain explorer ). If they differ much and this cursor is not updating, it means that GraphQL sync has been blocked

