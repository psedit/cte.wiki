# Motivation
## Electron-based client
In order to make our editor easy to use and cross-platform, we decided to use electron.
## Codemirror npm package
Writing the editor mechanics is a project in its own right. Therefore, we decided to reuse a fairly known editor.

## Locking versus consensus algorithms
Whenever multiple users are editing the same area in a file, conflicts will occur.
The server can mitigate this by prioritizing one user or by merging the non-conflicting edits, but this usually doesn't perform as well as end-users expect.
Therefore, the server either needs to have consensus algorithms like the raft-consensus algorithm or disallow these situations to occur in the first place.
We have chosen the latter option, because we couldn't find a consensus algorithm that we thought could be implemented in such a short span of time and we couldn't find an algorithm that performed as well as we would expect.

## Service based server architecture
To be able to better test separate models in the server architecture, we combined each cluster of similar API calls (e.g. file I/O) in a separate service.

# Limitations
## Left-out features
We wanted to provide git-integration, but this proved to be very difficult and we didn't think this was as important as getting the core features to work.

## Auto locking
It is currently not possible to move the cursor to an unlocked area and auto lock it when the user starts typing. This should not be too much work to make this, but we prioritized the minimal viable product tasks.