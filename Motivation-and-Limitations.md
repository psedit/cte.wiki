## Locking versus consensus algorithms
Whenever multiple users are editing the same area in a file, conflicts will occur.
The server can mitigate this by prioritizing one user or by merging the non-conflicting edits, but this usually doesn't perform as well as end-users expect.
Therefore, the server either needs to have consensus algorithms like the raft-consensus algorithm or disallow these situations to occur in the first place.
We have chosen the latter option, because we couldn't find a consensus algorithm that we thought could be implemented in such a short span of time and we couldn't find an algorithm that performed as well as we would expect.

## Service based server architecture
To be able to better test separate models in the server architecture, we combined each cluster of similar API calls (e.g. file I/O) in a separate service.