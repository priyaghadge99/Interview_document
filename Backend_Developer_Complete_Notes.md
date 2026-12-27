# Backend Developer Complete Notes

## Contents

- [Git Notes](#git-notes)
- [System Design Notes](#system-design-notes)
- [DSA Patterns Notes](#dsa-patterns-notes)
- [Agentic AI Notes](#agentic-ai-notes)
- [AWS Notes](#aws-notes)

## Git Notes

### 1 git init and git clone

`git init` turns a normal folder into a Git repository by creating a hidden `.git` folder. `git clone` copies an existing repository, including its full history, and sets up a remote called `origin` for you.

- `.git` holds everything: commits, branches, config and the staging area. Delete it and the history is gone.
- Use `init` for a brand new project, and `clone` when the code already exists on GitHub or GitLab.
- A clone downloads the history of all branches but checks out only the default one.

```bash
git init my-app
git clone https://github.com/user/repo.git
git clone --depth 1 <url>     # only the latest commit, faster
git remote -v                 # see where origin points
```

**Common mistake:** Running `git init` inside a folder that is already part of another repository. You end up with a nested repo, and the outer one stops tracking those files properly.

> **Interview: What is the difference between Git and GitHub?**

> Git is the version control tool that runs on your machine. GitHub is a hosting service for Git repositories, with pull requests, reviews and CI on top.

### 2 git status

Shows the state of your work. To read it, you need Git's three areas: the working directory (files you edit), the staging area (what goes into the next commit) and the repository (saved commits).

- Untracked: a new file Git has never seen.
- Modified: a tracked file you changed but have not staged.
- Staged: ready for the next commit.
- It also tells you if your branch is ahead of or behind the remote, based on your last fetch.

```bash
git status
git status -s          # short form
 M App.java            # modified, not staged
M  User.java           # modified and staged
?? notes.txt           # untracked
git diff               # changes not staged yet
git diff --staged      # changes going into the next commit
```

**Common mistake:** Committing without checking status, so `.env`, `target/` or IDE files go in. Add them to `.gitignore` before the first commit.

> **Interview: You added a file to .gitignore but Git still tracks it. Why?**

> `.gitignore` only affects untracked files. Remove it from tracking with `git rm --cached <file>` and commit.

### 3 git add and git commit

`git add` copies your changes into the staging area. `git commit` saves the staged snapshot permanently, with an author, date, message and a unique hash.

- Staging lets you split a messy working directory into clean, separate commits.
- Each commit points to its parent. That chain is your history.
- Good messages say what the commit does: "Fix null check in payment service", not "changes".

```bash
git add App.java           # one file
git add .                  # everything in this folder and below
git add -p                 # choose change by change
git commit -m "Add retry to payment client"
git commit --amend         # edit the last commit
```

**Common mistake:** Using `--amend` on a commit you have already pushed. It creates a new commit with a new hash, so your history no longer matches your teammates' copy.

> **Interview: What does a commit actually store?**

> A snapshot of the tracked files (as a tree object), the parent commit hash, the author, the committer and the message. Unchanged files are reused, not copied again.

### 4 git push and git pull

`git push` sends your local commits to the remote. `git pull` does two things at once: it fetches remote commits, then integrates them into your current branch with a merge or a rebase.

- The first push of a new branch needs `-u`, which links it to the remote branch.
- Push is rejected if the remote has commits you do not have. Pull first, then push.
- `git pull --rebase` avoids extra "Merge branch main" commits.

```bash
git push -u origin feature/login   # first push
git push                           # after that
git pull
git pull --rebase
git push --force-with-lease        # safer than --force
```

**Common mistake:** Using `git push --force` on a shared branch. It can erase a teammate's commits. `--force-with-lease` refuses if the remote has moved since you last fetched.

> **Interview: Your push was rejected as "non-fast-forward". What happened?**

> The remote branch has commits that are missing locally. Pull (or fetch and rebase), resolve any conflicts, then push again.

### 5 git fetch

Downloads new commits and branches from the remote but does not change your files or your local branches. It only updates remote-tracking branches such as `origin/main`.

- Safe to run at any time, even with unfinished work.
- `git pull` is `git fetch` followed by a merge or rebase.
- Use it when you want to look at the changes before you bring them in.

```bash
git fetch origin
git log main..origin/main --oneline   # commits you do not have
git diff main origin/main             # what changed
git merge origin/main                 # bring them in
git fetch --prune                     # remove deleted remote branches
```

**Common mistake:** Thinking `origin/main` is live. It is only a local copy from your last fetch.

> **Interview: When would you use fetch instead of pull?**

> When you want to review incoming changes first, or when you have local work and do not want an unexpected merge.

### 6 git switch and branches

A branch is just a movable pointer to a commit, so creating one is almost free. `git switch` moves you between branches, and `-c` creates a new one. It was added because `git checkout` did too many jobs.

- `HEAD` points to the branch you are on. Commit, and that branch moves forward.
- Create one branch per feature or bug fix. Keep it small and short-lived.
- Use `git restore` for undoing file changes, the other job that checkout used to do.

```bash
git switch -c feature/login     # create and move
git switch main                 # go back
git switch -                    # previous branch
git branch -a                   # list all branches
git branch -d feature/login     # delete a merged branch
git branch -D feature/login     # delete even if not merged
```

**Common mistake:** Creating a branch from an old `main`. Pull main first, or you will face conflicts later.

> **Interview: What is a detached HEAD?**

> HEAD points directly to a commit instead of a branch. New commits there belong to no branch, so create one with `git` `switch -c name` if you want to keep them.

### 7 git merge vs git rebase

Both bring changes from one branch into another. Merge keeps both histories and, if they have diverged, adds a merge commit. Rebase takes your commits and replays them on top of the other branch, so history looks like a straight line.

- Merge: true history, safe on shared branches, but more merge commits.
- Rebase: clean history, but your commits get new hashes.
- Fast-forward merge: if main has not moved, Git just moves the pointer.

```
before      A---B---C  main
                 \
                  D---E  feature
merge       A---B---C---M
                 \     /
                  D---E
rebase      A---B---C---D'---E'
git switch feature
git rebase main
git add . && git rebase --continue   # after fixing a conflict
git rebase --abort                   # give up, go back
```

**Common mistake:** Rebasing a branch that others are using. Their copy still has the old commits, and everyone gets duplicates and conflicts.

> **Interview: Which one do you use in your project?**

> A common answer: rebase your own feature branch on main to keep it current, then merge it through a pull request. Private branch, rebase. Shared branch, merge.

### 8 git stash

Saves your uncommitted changes on a separate stack and gives you a clean working directory. Useful when an urgent bug comes in and you are not ready to commit.

- `pop` applies the stash and removes it. `apply` keeps it in the list.
- By default, untracked files are not stashed. Use `-u` to include them.
- You can have many stashes, so give them names.

```bash
git stash push -m "half-done login form"
git stash -u                # include untracked files
git stash list
git stash pop               # latest one
git stash apply stash@{1}   # a specific one
git stash drop stash@{1}
```

**Common mistake:** Using stash as long-term storage. Stashes are local and easy to forget. For anything over a day, commit to a branch instead.

> **Interview: What happens if git stash pop causes a conflict?**

> Git applies the changes with conflict markers and keeps the stash in the list. Fix the conflict, then remove it yourself with `git` `stash drop`.

### 9 git log

Shows the commit history. With the right options it answers real questions: who changed this, when, and why.

- `--oneline --graph --all` gives the clearest picture of branches.
- `-S` finds the commits that added or removed a piece of text. Very useful in production debugging.
- `git blame` shows who last changed each line of a file.

```bash
git log --oneline --graph --all
git log -p UserService.java          # history of one file, with diffs
git log --author="Asha" --since="2 weeks ago"
git log -S "calculateTax"            # who added or removed this?
git show a1b2c3d                     # one commit in full
git blame UserService.java
```

**Common mistake:** Scrolling through hundreds of commits to find a bug. `git bisect` does a binary search through history and finds the bad commit in a few steps.

> **Interview: A bug appeared in the last 200 commits. How do you find the commit?**

> Use `git bisect start`, mark the current commit bad and an old one good, then test what Git checks out. About 8 tests are enough for 200 commits.

### 10 git reset vs git revert

Both undo work, but in different ways. Reset moves your branch pointer back, as if the commits never happened. Revert adds a new commit that does the opposite of an old one, so history stays intact.

- `--soft`: undo the commit, keep changes staged.
- `--mixed` (default): undo the commit, keep changes unstaged.
- `--hard`: undo the commit and delete the changes from your files.

```bash
git reset --soft HEAD~1     # redo the last commit
git reset HEAD~1            # uncommit and unstage
git reset --hard HEAD~1     # throw the work away
git revert a1b2c3d          # safe undo on a shared branch
git revert -m 1 <merge>     # undo a merge commit
git restore App.java        # discard changes in one file
```

**Common mistake:** Running `reset --hard` with uncommitted work. Changes that were never staged or committed cannot be recovered by Git.

> **Interview: A bad commit is already on main. Reset or revert?**

> Revert. Others already have that commit, so rewriting history would break their copies. Revert is a normal new commit that everyone can pull.

### 11 git cherry-pick

Copies the change from one specific commit onto your current branch. Useful when you need a single fix, not the whole branch.

- The new commit has the same change but a different hash.
- Typical case: a hotfix made on `main` is also needed on `release/2.1`.
- `-x` adds a line to the message saying where the commit came from.

```bash
git switch release/2.1
git cherry-pick a1b2c3d
git cherry-pick -x a1b2c3d         # record the source commit
git cherry-pick a1b2c3d^..f4e5d6c  # a range, first one included
git cherry-pick --continue         # after a conflict
git cherry-pick --abort
```

**Common mistake:** Using it as a replacement for merging. Many cherry-picks create duplicate commits and make later merges confusing.

> **Interview: How is cherry-pick different from merge?**

> Merge brings in all the missing commits and records the relationship between branches. Cherry-pick copies only the chosen commit and records no relationship.

### 12 git reflog

A private log of every position HEAD has had on your machine. Even when a commit is no longer on any branch, the reflog still knows its hash, so you can bring it back.

- Saves you after a wrong `reset --hard`, a deleted branch or a bad rebase.
- It is local only. It is not pushed and not cloned.
- By default, entries last 90 days, or 30 days for commits no longer reachable from the branch.

```bash
git reflog
a1b2c3d HEAD@{0}: reset: moving to HEAD~2
f4e5d6c HEAD@{1}: commit: Add payment retry
git reset --hard f4e5d6c         # go back to it
git switch -c recovered f4e5d6c  # or restore it as a branch
```

**Common mistake:** Panicking and cloning the repository again. The new clone has no reflog, so you lose the easiest way to recover.

> **Interview: You deleted a branch that was not merged. Can you recover it?**

> Yes. Find its last commit in `git reflog`, then run `git switch -c` `branch-name <hash>`. It works because the commits still exist until Git cleans them up.

## System Design Notes

### 1 Vertical vs horizontal scaling

Scaling means handling more load. Vertical scaling gives one machine more CPU and RAM. Horizontal scaling adds more machines and shares the work between them.

- Vertical is simple and needs no code change, but hardware has a limit and one machine is a single point of failure.
- Horizontal gives you room to grow and survives a server failure, but needs load balancing and careful handling of state.
- Keep app servers stateless. Store sessions in Redis or use tokens, so any server can handle any request.

```
Vertical:    4 CPU, 8 GB   ->   32 CPU, 128 GB
Horizontal:  1 server      ->   10 servers + load balancer
```

**Example:** Your ticket app is slow on sale day. Adding app servers helps only if the app is the bottleneck. If the database is at 100% CPU, more app servers make it worse.

**Common mistake:** Saying "just add more servers" without finding the bottleneck first.

> **Interview: Why is it harder to scale a database horizontally than an app server?**

> App servers can be stateless copies. A database holds state, so data must be copied or split, and that brings consistency and cross-node query problems.

### 2 Load balancing

A load balancer sits in front of your servers and decides which one gets each request. It also runs health checks and stops sending traffic to servers that fail.

- Round robin: each server in turn. Good when servers and requests are similar.
- Least connections: the server with the fewest active connections. Good when some requests are much longer than others.
- IP hash: the same client goes to the same server.
- Layer 4 routes by IP and port, and is fast. Layer 7 reads HTTP, so it can route by path or header.

```
Client -> Load balancer -> App 1  (healthy)
                        -> App 2  (healthy)
                        -> App 3  (failed check, no traffic)
```

**Example:** `/api/orders` goes to the order service and `/images` goes to the media servers. That is Layer 7 routing.

**Common mistake:** Running only one load balancer. It becomes the single point of failure. Use an active-passive or active-active pair, or a managed service.

> **Interview: What are sticky sessions, and why avoid them?**

> They tie a user to one server. If it dies, the session is lost, and load becomes uneven. Keep session data in a shared store instead.

### 3 Caching

A cache stores frequently used data in fast storage, usually memory, so you do not repeat slow database calls. It reduces latency and database load.

- Layers: browser, CDN, application memory, Redis, database buffer.
- Cache-aside: check the cache, on a miss read the database, then fill the cache. The most common pattern.
- Write-through: write to cache and database together. Write-back: write to cache now, database later (fast, but data can be lost).
- Eviction: LRU removes the least recently used key. TTL removes keys after a set time.

```
value = cache.get(key)
if value == null:
    value = db.read(key)
    cache.set(key, value, ttl = 10 min)
return value
on update:  db.write(key, v);  cache.delete(key)
```

**Common mistake:** Forgetting cache stampede. When a hot key expires, thousands of requests hit the database together. Use a lock so one request refills it, and add random jitter to TTLs.

> **Interview: On an update, why delete the cache entry instead of updating it?**

> Two updates at the same time can write to the cache in the wrong order and leave old data there. Deleting lets the next read load the fresh value. A small race still exists, so keep a TTL as well.

### 4 SQL vs NoSQL

SQL databases store data in tables with a fixed schema, relations and strong transactions. NoSQL is a family of databases that trade some of those features for flexible data models and easier horizontal scaling.

- SQL (PostgreSQL, MySQL): joins, ACID transactions, complex queries.
- Document (MongoDB): flexible JSON-like records.
- Key-value (Redis, DynamoDB): very fast lookup by key.
- Wide-column (Cassandra): very high write volume. Graph (Neo4j): relationships.

**Example:** In an e-commerce app, orders and payments fit SQL because they need transactions. The product catalogue fits a document store because every category has different attributes. The cart fits a key-value store.

**Common mistake:** Saying "NoSQL is faster" or "SQL does not scale". Both depend on the access pattern. Many large systems run on sharded SQL, and several NoSQL databases support transactions.

> **Interview: How do you choose in an interview?**

> Ask three things: Do I need transactions across records? Are my queries known in advance or ad hoc? How much data and write traffic? Start with SQL unless an answer clearly points the other way.

### 5 Indexing

An index is a separate, sorted structure that helps the database find rows without scanning the whole table. Most relational databases use a B-Tree (or B+ Tree) by default.

- Lookup is O(log n). A tree over millions of rows is usually only 3 or 4 levels deep.
- Every insert, update or delete must also update the index, so too many indexes slow down writes.
- Composite index: column order matters. `(user_id, created_at)` helps filters on `user_id`, but generally not on `created_at` alone.
- Covering index: contains every column the query needs, so the table itself need not be read.

```sql
CREATE INDEX idx_orders_user_date
  ON orders (user_id, created_at);
EXPLAIN SELECT * FROM orders
WHERE user_id = 42 ORDER BY created_at DESC;
```

**Common mistake:** Wrapping the column in a function, like `WHERE` `YEAR(created_at) = 2026`. A normal index cannot be used well. Write a date range instead.

> **Interview: You have an index but the query is still slow. Why?**

> Perhaps the filter matches a large part of the table, the column order is wrong, there is a function or type conversion on the column, or statistics are old. Check with `EXPLAIN`.

### 6 Replication and sharding

Replication keeps copies of the same data on several nodes. Sharding splits the data so that each node holds a different part. Large systems usually use both.

- Replication improves read capacity and availability. Writes still go to the leader in a leader-follower setup.
- Sharding improves write capacity and storage.
- Range sharding is simple but can create hot shards. Hash sharding spreads evenly but makes range queries hard.
- A good shard key has many values, spreads load evenly and appears in most queries.

```
Replication:  Leader (all data) -> Follower 1, Follower 2
Sharding:     hash(user_id) % 4  -> Shard 0 | 1 | 2 | 3
```

**Example:** For a ticket app, sharding by `event_id` puts one big concert on one shard, which becomes hot. Sharding bookings by `user_id` spreads the load, but "all bookings for this event" now needs every shard.

**Common mistake:** Sharding too early. Try indexes, caching, read replicas and a bigger machine first. Sharding makes joins, transactions and migrations much harder.

> **Interview: What is replication lag?**

> With asynchronous replication, followers are slightly behind the leader. A user may save a profile and then read the old one. Fix it by reading from the leader right after a write.

### 7 CAP theorem and consistency

In a distributed system, network partitions will happen. During a partition you must choose: stay consistent and reject some requests, or stay available and possibly return old data.

- CP: refuse rather than give a wrong answer. Suits payments, seat booking, inventory.
- AP: always answer, sync later. Suits likes, view counts, feeds.
- Strong consistency: every read sees the latest write.
- Eventual consistency: copies agree after some time if there are no new writes.
- PACELC adds: even without a partition, you trade latency against consistency.

```
Quorum rule:  R + W > N
N = 3 copies, W = 2, R = 2   ->   reads overlap the latest write
```

**Common mistake:** Saying "choose any two of three". Partition tolerance is not optional in a distributed system. The real choice is C or A while a partition lasts.

> **Interview: Is a like count CP or AP?**

> AP. If one user sees 1,000 and another sees 1,003 for a few seconds, nobody is harmed. For the last seat in a movie hall, you would choose consistency.

### 8 Message queues

A queue lets one service hand over work without waiting for another to finish. The producer writes a message and moves on. The consumer processes it at its own speed.

- Benefits: loose coupling, absorbing traffic spikes, retries, parallel processing.
- RabbitMQ and SQS are classic queues: a message is removed after it is processed.
- Kafka is a log: messages stay for the retention period, and each consumer group tracks its own offset.
- Kafka guarantees order only inside one partition.

```
Order service -> [ order.created ] -> Email service
                                   -> Inventory service
                                   -> Analytics
```

**Example:** If a Kafka consumer crashes, its partitions are reassigned to others in the group. They continue from the last committed offset, so some messages may be processed twice.

**Common mistake:** Assuming each message arrives exactly once. Plan for at-least-once delivery and make consumers idempotent. Send messages that keep failing to a dead-letter queue.

> **Interview: How do you keep all events of one order in sequence in Kafka?**

> Use the order ID as the message key. The same key goes to the same partition, as long as the number of partitions does not change.

### 9 API gateway and rate limiting

An API gateway is the single entry point for clients. It routes requests to the right service and handles common work: authentication, TLS, logging and rate limiting. Rate limiting caps how many requests a client can make in a period.

- Fixed window: simple, but allows a burst at the window edge.
- Sliding window: more accurate, needs more memory or calculation.
- Token bucket: tokens refill at a steady rate and each request uses one. Allows short bursts.
- Return HTTP `429 Too Many Requests`, with a `Retry-After` header.

```
Token bucket: capacity 10, refill 5 per second
request arrives:
    refill tokens by time passed (max 10)
    if tokens >= 1:  tokens -= 1;  allow
    else:            reject with 429
```

**Common mistake:** Keeping the counter in each server's memory. With 10 servers a user gets 10 times the limit. Keep it in Redis and update it atomically, for example with a Lua script.

> **Interview: What is the difference between an API gateway and a load balancer?**

> A load balancer spreads traffic across copies of a service. A gateway understands APIs: it picks the service and applies auth, limits and transformations. They are often used together.

### 10 Consistent hashing

With `hash(key) % N`, changing the number of servers moves almost every key. Consistent hashing puts servers and keys on a ring, so adding or removing a server moves only a small part of the keys.

- Hash each server to a point on the ring. Hash each key too.
- A key belongs to the first server found moving clockwise.
- With N servers, adding one moves roughly 1/(N+1) of the keys.
- Virtual nodes: each server gets many points on the ring, so load is more even.

```
Ring:   A ---- k1 ---- B ---- k2 ---- C ---- (back to A)
k1 -> B      k2 -> C
Remove B:  k1 -> C       k2 stays on C
```

**Example:** Going from 4 to 5 cache servers with modulo moves about 80% of keys, and your database takes the misses. With consistent hashing it is about 20%.

**Common mistake:** Forgetting virtual nodes. With few points on the ring, one server can own a huge range, and when a server dies its entire load falls on one neighbour.

> **Interview: Where is it used in real systems?**

> In Cassandra and DynamoDB-style partitioning, in distributed caches, and in some load balancers. Redis Cluster uses a different idea: 16,384 fixed hash slots.

### 11 Idempotency and Saga

An operation is idempotent if doing it twice has the same effect as doing it once. A Saga handles a transaction across several services: each step commits locally, and if a later step fails, earlier steps are undone by compensating actions.

- Retries are normal in distributed systems, so payment and order APIs need idempotency.
- The client sends a unique key. The server stores it with the result and returns the same result for repeats.
- Choreography: services react to each other's events. Orchestration: one coordinator tells each service what to do.

```
POST /payments
Idempotency-Key: 7f3c-91ab
Saga:   create order -> reserve stock -> charge card (fails)
Undo:   cancel order <- release stock <-
```

**Common mistake:** Checking "does this key exist?" and then inserting as two separate steps. Two parallel requests can both pass. Use a unique constraint so the database rejects the second.

> **Interview: Why not use two-phase commit everywhere?**

> 2PC holds locks while all participants agree, so one slow or failed service blocks the rest. Saga avoids long locks, but you accept eventual consistency and must write the undo steps.

### 12 Resilience and observability

In a distributed system something is always failing. Resilience patterns stop one failure from spreading. Observability tells you what failed and where.

- Timeout: never wait forever. Retry: only for temporary errors, with exponential backoff and jitter.
- Circuit breaker: after too many failures, stop calling the service for a while and fail fast.
- Bulkhead: separate thread or connection pools, so one slow dependency cannot use them all.
- Logs say what happened, metrics say how much, traces say where the time went.

```
CLOSED --(failure rate too high)--> OPEN
OPEN --(wait time over)--> HALF-OPEN
HALF-OPEN --(test calls pass)--> CLOSED
HALF-OPEN --(test calls fail)--> OPEN
```

**Example:** The payment service becomes slow. Order service threads wait, the pool fills, and now orders are down too. A timeout and a circuit breaker stop this cascade. In Spring Boot, Resilience4j provides both.

**Common mistake:** Retrying immediately at every layer. Three services with 3 attempts each can turn one request into 27 calls on a service that is already struggling.

> **Interview: Which metrics would you watch first?**

> The four golden signals: latency, traffic, errors and saturation. Use p95 and p99 latency, because an average hides the slow requests.

## DSA Patterns Notes

### 1 Two pointers

Use two indexes instead of two nested loops. On sorted data, each comparison tells you which pointer to move, so you skip pairs that cannot be the answer.

- Use it when: the array is sorted, or you need a pair, a palindrome check, or in-place removal.
- Opposite ends: pair sum, container with most water.
- Same direction: remove duplicates, move zeroes.

**Example:** Two Sum II. If the sum is too small, move left forward. If too big, move right back.

```java
int[] twoSum(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l < r) {
        int sum = a[l] + a[r];
        if (sum == target) return new int[]{l + 1, r + 1};
        if (sum < target) l++;
        else r--;
    }
    return new int[]{-1, -1};
}
```

**Complexity:** Time O(n), space O(1)

**Common mistake:** Using opposite-end pointers on unsorted data. For unsorted Two Sum, use a HashMap.

**Practise next:** 3Sum, Container With Most Water, Valid Palindrome

### 2 Sliding window

Keep a window over a contiguous part of the array or string. Expand it from the right, and shrink it from the left when it breaks the rule. Each element enters and leaves once, so the work is linear.

- Use it when: the question says longest, shortest or maximum, with subarray or substring.
- Fixed window: size k is given. Variable window: the size depends on a condition.

**Example:** Longest Substring Without Repeating Characters. Remember where each character was last seen, and jump the left side past it.

```java
int longest(String s) {
    Map<Character, Integer> last = new HashMap<>();
    int left = 0, best = 0;
    for (int r = 0; r < s.length(); r++) {
        char c = s.charAt(r);
        if (last.containsKey(c))
            left = Math.max(left, last.get(c) + 1);
        last.put(c, r);
        best = Math.max(best, r - left + 1);
    }
    return best;
}
```

**Complexity:** Time O(n), space O(k), where k is the number of different characters

**Common mistake:** Forgetting `Math.max` for left. On "abba" the window would move backwards. Also, sum-based windows do not work with negative numbers. Use prefix sum there.

**Practise next:** Minimum Window Substring, Longest Repeating Character Replacement, Permutation in String

### 3 Fast and slow pointers

Two pointers move through a list at different speeds. If there is a cycle, the fast one eventually meets the slow one. If not, fast reaches the end.

- Use it when: a linked list question is about cycles, the middle node, or the nth node from the end.
- When fast reaches the end, slow is at the middle.

**Example:** Linked List Cycle. In a loop, the gap between the pointers shrinks by one each step, so they must meet.

```java
boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```

**Complexity:** Time O(n), space O(1)

**Common mistake:** Checking only `fast != null`. Then `fast.next.next` throws a NullPointerException on lists with an odd number of nodes.

**Practise next:** Linked List Cycle II, Middle of the Linked List, Find the Duplicate Number

### 4 Prefix sum

Store running totals so the sum of any range is one subtraction: sum(i..j) = prefix[j] - prefix[i-1]. With a HashMap, you can also count subarrays with a given sum.

- Use it when: you have many range-sum queries, or need subarrays with sum k, including negative numbers.

**Example:** Subarray Sum Equals K. If the current total is S, every earlier total equal to S - k gives one valid subarray.

```java
int subarraySum(int[] a, int k) {
    Map<Integer, Integer> seen = new HashMap<>();
    seen.put(0, 1);
    int sum = 0, count = 0;
    for (int x : a) {
        sum += x;
        count += seen.getOrDefault(sum - k, 0);
        seen.merge(sum, 1, Integer::sum);
    }
    return count;
}
```

**Complexity:** Time O(n), space O(n)

**Common mistake:** Leaving out `seen.put(0, 1)`. You would miss subarrays that start at index 0.

**Practise next:** Range Sum Query, Contiguous Array, Product of Array Except Self

### 5 Binary search

Look at the middle, decide which half cannot contain the answer, and drop it. The data does not have to be fully sorted. You only need a way to rule out one half.

- Use it when: data is sorted or rotated, or you need the minimum value that works ("search on answer").

**Example:** Search in Rotated Sorted Array. At least one half is always sorted. Check whether the target lies inside it.

```java
int search(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l <= r) {
        int m = l + (r - l) / 2;
        if (a[m] == target) return m;
        if (a[l] <= a[m]) {               // left half sorted
            if (a[l] <= target && target < a[m]) r = m - 1;
            else l = m + 1;
        } else {                          // right half sorted
            if (a[m] < target && target <= a[r]) l = m + 1;
            else r = m - 1;
        }
    }
    return -1;
}
```

**Complexity:** Time O(log n), space O(1)

**Common mistake:** Writing `(l + r) / 2`, which can overflow for large values, or mixing up `l <= r` and `l < r`, which causes infinite loops.

**Practise next:** Koko Eating Bananas, Find Minimum in Rotated Sorted Array, Find First and Last Position

### 6 Monotonic stack

A stack whose values stay in increasing or decreasing order. When a new element breaks the order, pop. The new element is the answer for everything you pop.

- Use it when: the question asks for the next or previous greater or smaller element.
- Store indexes, not values, so you can calculate distance.

**Example:** Daily Temperatures. The stack holds days still waiting for a warmer day.

```java
int[] dailyTemperatures(int[] t) {
    int[] ans = new int[t.length];
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < t.length; i++) {
        while (!st.isEmpty() && t[i] > t[st.peek()]) {
            int j = st.pop();
            ans[j] = i - j;
        }
        st.push(i);
    }
    return ans;
}
```

**Complexity:** Time O(n), because each index is pushed and popped at most once. Space O(n)

**Common mistake:** Thinking it is O(n²) because of the inner while loop. Explain the "pushed once, popped once" argument in the interview.

**Practise next:** Next Greater Element, Largest Rectangle in Histogram, Online Stock Span

### 7 Merge intervals

Sort intervals by start time. After sorting, an interval can only overlap with the last one you kept, so one pass is enough.

- Use it when: you see meetings, bookings, time ranges or overlaps.
- Two intervals overlap if next.start &lt;= current.end.

```java
int[][] merge(int[][] in) {
    Arrays.sort(in, (x, y) -> Integer.compare(x[0], y[0]));
    List<int[]> out = new ArrayList<>();
    for (int[] cur : in) {
        int[] last = out.isEmpty() ? null : out.get(out.size() - 1);
        if (last == null || cur[0] > last[1]) out.add(cur);
        else last[1] = Math.max(last[1], cur[1]);
    }
    return out.toArray(new int[0][]);
}
```

**Complexity:** Time O(n log n) for sorting, space O(n)

**Common mistake:** Setting `last[1] = cur[1]` without `Math.max`. For [1,10] and [2,3] the answer would wrongly become [1,3].

**Practise next:** Insert Interval, Non-overlapping Intervals, Meeting Rooms II

### 8 Heap and Top K

A heap gives you the smallest or largest element in O(1), and adds or removes in O(log n). To find the K largest, keep a min-heap of size K. Its top is the Kth largest.

- Use it when: you see top K, Kth largest, K closest, merging K lists, or the median of a stream.
- In Java, `PriorityQueue` is a min-heap by default.

```java
int findKthLargest(int[] a, int k) {
    PriorityQueue<Integer> heap = new PriorityQueue<>();
    for (int x : a) {
        heap.offer(x);
        if (heap.size() > k) heap.poll();  // drop the smallest
    }
    return heap.peek();
}
```

**Complexity:** Time O(n log k), space O(k)

**Common mistake:** Using a max-heap with all n elements. It works, but uses O(n) space. Also avoid `(a, b) -> a - b` as a comparator, since it can overflow. Use `Integer.compare`.

**Practise next:** Top K Frequent Elements, Merge K Sorted Lists, Find Median from Data Stream

### 9 BFS and DFS

Two ways to visit a tree, graph or grid. BFS uses a queue and goes level by level. DFS uses recursion or a stack and goes as deep as possible first.

- Use BFS for the shortest path when every step costs the same, and for level-order traversal.
- Use DFS for connected components, path existence and exploring everything.

**Example:** Number of Islands. Each time you find land, count one island and sink all the land connected to it.

```java
int numIslands(char[][] g) {
    int count = 0;
    for (int r = 0; r < g.length; r++)
        for (int c = 0; c < g[0].length; c++)
            if (g[r][c] == '1') { count++; sink(g, r, c); }
    return count;
}
void sink(char[][] g, int r, int c) {
    if (r < 0 || c < 0 || r == g.length || c == g[0].length
            || g[r][c] != '1') return;
    g[r][c] = '0';
    sink(g, r + 1, c); sink(g, r - 1, c);
    sink(g, r, c + 1); sink(g, r, c - 1);
}
```

**Complexity:** Time O(rows x cols), space O(rows x cols) in the worst case for recursion

**Common mistake:** In BFS, marking a node visited when you remove it from the queue. Mark it when you add it, or the same node enters many times.

**Practise next:** Rotting Oranges, Word Ladder, Clone Graph

### 10 Backtracking

Build a solution step by step. Choose an option, explore further, then undo the choice and try the next. It is DFS over all possible decisions.

- Use it when: the question asks for all combinations, permutations, subsets or valid arrangements.
- The template is always: choose, explore, un-choose.

```java
List<List<Integer>> subsets(int[] a) {
    List<List<Integer>> out = new ArrayList<>();
    build(a, 0, new ArrayList<>(), out);
    return out;
}
void build(int[] a, int start, List<Integer> cur,
           List<List<Integer>> out) {
    out.add(new ArrayList<>(cur));        // copy
    for (int i = start; i < a.length; i++) {
        cur.add(a[i]);                    // choose
        build(a, i + 1, cur, out);        // explore
        cur.remove(cur.size() - 1);       // un-choose
    }
}
```

**Complexity:** Time O(n x 2^n), space O(n) for recursion, not counting the output

**Common mistake:** Adding `cur` directly to the result without copying. Every entry then points to the same list, which ends up empty.

**Practise next:** Permutations, Combination Sum, N-Queens

### 11 Topological sort

Puts the nodes of a directed graph in an order where every dependency comes first. It works only if the graph has no cycle.

- Use it when: you see prerequisites, build order or task dependencies.
- Kahn's algorithm: start with nodes that have no incoming edges, remove them, repeat.

**Example:** Course Schedule. If you can finish all the courses, there is no cycle.

```java
boolean canFinish(int n, int[][] pre) {
    List<List<Integer>> g = new ArrayList<>();
    for (int i = 0; i < n; i++) g.add(new ArrayList<>());
    int[] in = new int[n];
    for (int[] p : pre) { g.get(p[1]).add(p[0]); in[p[0]]++; }
    Deque<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (in[i] == 0) q.add(i);
    int done = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        done++;
        for (int v : g.get(u)) if (--in[v] == 0) q.add(v);
    }
    return done == n;
}
```

**Complexity:** Time O(V + E), space O(V + E)

**Common mistake:** Reversing the edge. [a, b] means b must come before a, so the edge goes from b to a.

**Practise next:** Course Schedule II, Alien Dictionary, Minimum Height Trees

### 12 Dynamic programming

Break a problem into smaller ones that repeat, solve each once and store the answer. If plain recursion solves the same input again and again, DP helps.

- Use it when: you need a count of ways, a minimum or maximum, or "is it possible", and choices affect later choices.
- Steps: define the state, write the recurrence, set base cases, decide the order.
- Memoization is top-down recursion with a cache. Tabulation fills a table bottom-up.

**Example:** Coin Change. State: dp[x] is the fewest coins to make x. Recurrence: dp[x] = min(dp[x - coin] + 1).

```java
int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);          // "impossible"
    dp[0] = 0;
    for (int x = 1; x <= amount; x++)
        for (int c : coins)
            if (c <= x) dp[x] = Math.min(dp[x], dp[x - c] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}
```

**Complexity:** Time O(amount x coins), space O(amount)

**Common mistake:** Going greedy with the biggest coin. For coins 1, 3, 4 and amount 6, greedy gives 4+1+1 (3 coins), but 3+3 needs only 2.

**Practise next:** Climbing Stairs, House Robber, Longest Common Subsequence, 0/1 Knapsack

## Agentic AI Notes

### 1 LLM basics

A Large Language Model predicts the next token from the text so far, again and again. It does not look up facts in a database. It produces likely text, which is why it can sound confident and still be wrong.

- Token: a piece of text, often part of a word. You pay per token, for input and output.
- Context window: the maximum tokens the model can consider at once, including your prompt, the history and its reply.
- Temperature: low values give more predictable output, high values more variety.
- The model has a knowledge cutoff. Newer or private information must be given in the prompt.

```
"Backend developer" -> ["Back", "end", " developer"]   (example)
-> model gives a probability for each possible next token
-> one is picked -> added to the text -> repeat
```

**Common mistake:** Assuming the API remembers you. Most chat APIs are stateless, so your app sends the earlier messages again on each call.

> **Interview: What is a hallucination, and how do you reduce it?**

> Output that sounds right but is false. Reduce it by giving source documents (RAG), asking for citations, allowing "I don't know", and validating the output in code.

### 2 Prompt engineering

Writing instructions so the model gives reliable output. In an application, a prompt is part of your code, so version it and test it.

- A good prompt has a role, a clear task, context, constraints and the output format.
- Zero-shot: only instructions. Few-shot: a few examples of input and expected output.
- For harder problems, ask the model to work step by step, or split the task into several calls.
- Keep fixed rules in the system message and user data in the user message.

```
System: You classify support tickets for an online store.
        Reply with one word: BILLING, DELIVERY or OTHER.
        If unsure, reply OTHER.
User:   "I was charged twice for order 8841"
Model:  BILLING
```

**Common mistake:** Writing only what not to do. "Do not be long" is weak. "Answer in at most two sentences" is clear.

> **Interview: What is prompt injection?**

> Text from a user or document that tries to override your instructions, like "ignore previous rules". No prompt fully prevents it, so limit what tools can do and check actions in code.

### 3 Structured output

Your code cannot work reliably with free text. Structured output makes the model return data in a fixed shape, usually JSON that follows a schema.

- Many model APIs support JSON schema directly. This is stronger than only asking for JSON in the prompt.
- Describe each field in the schema. The descriptions guide the model.
- Always validate. The shape can be right while the value is wrong.

```java
record Ticket(String category, int priority, String summary) {}
// Spring AI
Ticket t = chatClient.prompt()
    .user("Classify: charged twice for order 8841")
    .call()
    .entity(Ticket.class);
```

**Common mistake:** Extracting values with regex from a normal reply. One small change in wording breaks it.

> **Interview: What do you do if the output fails validation?**

> Retry once or twice and include the validation error in the prompt. If it still fails, use a fallback or send it to a person. Never loop without a limit.

### 4 Embeddings and vector databases

An embedding is a list of numbers that represents the meaning of a text. Texts with similar meaning get vectors that are close together, so you can search by meaning and not only by exact words.

- Closeness is usually measured with cosine similarity.
- A vector database stores these vectors and finds the nearest ones quickly, using an approximate index such as HNSW.
- Options: pgvector (PostgreSQL extension), Qdrant, Milvus, Weaviate, Pinecone.

```
"How do I get my money back?"  -> [0.12, -0.83, ...]
"Refund policy"                -> [0.10, -0.79, ...]   close
"Office timings"               -> [-0.66, 0.21, ...]   far
```

**Example:** A normal keyword search for "money back" misses the "Refund policy" page. Vector search finds it.

**Common mistake:** Using one embedding model for documents and another for queries. The vectors are not comparable. If you change the model, embed all documents again.

> **Interview: When is keyword search better?**

> For exact terms such as error codes, product IDs and names. Many systems combine both, which is called hybrid search.

### 5 RAG

Retrieval-Augmented Generation. Before asking the model, you find relevant documents and add them to the prompt. The model answers from your data without being retrained.

- Indexing: load documents, split into chunks, create embeddings, store them.
- Query: embed the question, find the closest chunks, add them to the prompt, generate.
- Chunk size matters. Too small loses context, too big adds noise. Overlap helps at the edges.
- A re-ranker can reorder the results so the best chunks come first.

```
Documents -> chunks -> embeddings -> vector DB
                                        |
Question -> embedding -> top 5 chunks --+
                                        v
        prompt = rules + chunks + question -> LLM -> answer
```

**Common mistake:** Blaming the model for wrong answers when retrieval is the problem. First check whether the right chunk was found at all.

> **Interview: RAG or fine-tuning?**

> RAG for knowledge that changes or needs sources. Fine-tuning for style, format or a narrow skill. Fine-tuning is a poor way to add facts you need to update.

### 6 Tool calling

Also called function calling. You describe functions to the model. When one is needed, the model returns its name and arguments. Your code runs it and sends the result back. The model never runs anything itself.

- Each tool needs a clear name, a description and a parameter schema. The model chooses using these.
- Return useful errors as text, so the model can correct itself.
- Tools are what connect an LLM to your APIs, database and the real world.

```java
User:  Where is order 8841?
Model: call getOrderStatus(orderId = "8841")
App:   runs it -> {"status":"SHIPPED","eta":"Friday"}
Model: Your order has shipped and should arrive on Friday.
// Spring AI
@Tool(description = "Get the current status of an order by its ID")
String getOrderStatus(String orderId) { ... }
```

**Common mistake:** Trusting the arguments. Treat them like input from an unknown user: validate them, and check that this user is allowed to see this order.

> **Interview: What happens if you give an agent 100 tools?**

> Descriptions use up context and the model picks the wrong tool more often. Give it only the tools the task needs, or route to smaller specialised agents.

### 7 Agent loop (ReAct)

An agent is an LLM in a loop with tools and a goal. ReAct means Reason and Act: the model thinks about the next step, calls a tool, reads the result, and repeats until it is done.

- Workflow: your code fixes the steps. Agent: the model decides the steps.
- Always add stop conditions: maximum steps, time limit, cost limit.
- If the steps are known in advance, a simple workflow is cheaper and more reliable.

```
messages = [goal]
for step in 1..MAX_STEPS:
    reply = llm(messages, tools)
    messages.add(reply)
    if reply has no tool call:
        return reply.text
    result = run(reply.toolCall)
    messages.add(result)
return "Stopped: step limit reached"
```

**Common mistake:** No step limit. An agent that keeps getting the same error can repeat the call forever and run up a large bill.

> **Interview: What is the difference between a chatbot and an agent?**

> A chatbot answers a message. An agent works towards a goal: it picks actions, uses tools, looks at results and changes its plan.

### 8 Memory

A model remembers nothing between calls. Memory is something your application builds by deciding what to store and what to put back into the prompt.

- Short-term: messages of the current conversation. Limited by the context window.
- Long-term: facts kept across sessions in a database or vector store.
- To control size, keep the last N messages, or summarise the older ones.
- Long-term memory follows a cycle: extract facts, store, retrieve relevant ones, update or delete.

```
prompt = system rules
       + long-term facts about this user   (top 3 relevant)
       + summary of older messages
       + last 10 messages
       + new question
```

**Common mistake:** Sending the full history every time. Cost and latency grow with each turn, and important details get lost in a long prompt.

> **Interview: How do you stop one user's memory from reaching another?**

> Filter by user or tenant ID in the storage query itself, in your code. Never depend on a prompt instruction for data isolation.

### 9 MCP (Model Context Protocol)

An open standard for connecting AI applications to tools and data. Anthropic introduced it in November 2024. You write one MCP server for a system, and any compatible AI application can use it.

- Host: the AI application. Client: the connector inside it. Server: exposes the capabilities.
- Servers can offer tools (actions), resources (data to read) and prompts (reusable templates).
- Messages use JSON-RPC 2.0. Local servers usually run over stdio, remote ones over HTTP.

```
Without MCP:  5 apps x 10 systems = 50 custom integrations
With MCP:     5 clients + 10 servers = 15 pieces
AI app (host + client) <--JSON-RPC--> MCP server --> Database
```

**Common mistake:** Installing any MCP server you find. It runs with the access you give it, and its tool descriptions go into the prompt. Use trusted sources and minimum permissions.

> **Interview: Does MCP replace tool calling?**

> No. Tool calling is how the model asks for a function. MCP is a standard way for applications to discover tools and run them. They work together.

### 10 Multi-agent orchestration

Several specialised agents work on one task. Each has its own instructions, tools and context, so each stays focused.

- Supervisor: one agent plans, gives work to others and combines results.
- Sequential: output of one agent is input for the next.
- Parallel: independent subtasks run at the same time.
- Evaluator loop: one agent writes, another reviews, until it is good enough.

```
                 Supervisor
               /     |      \
      Researcher   Coder   Reviewer
               \     |      /
                Final answer
```

**Example:** For a pull request, one agent checks security, one checks performance, one checks tests, and the supervisor merges the comments.

**Common mistake:** Starting with many agents. Each adds cost, latency and new failure points. Begin with one agent and split only when it clearly struggles.

> **Interview: What is the hardest part?**

> Passing context. A sub-agent knows only what it is told, so vague handovers give wrong results. Use a clear task, the needed data and a fixed output format.

### 11 Guardrails and human approval

Guardrails are checks around the model that keep it safe and on topic. Human-in-the-loop means a person approves important actions before they happen.

- Input checks: block abuse, detect injection attempts, remove personal data.
- Output checks: validate the schema, filter unsafe content, confirm claims against sources.
- Action checks: permissions, spending limits, approval for risky steps.
- Sort tools by risk. Reading is usually automatic. Deleting, paying or emailing needs approval.

```
if tool.risk == HIGH:
    save state
    ask a person to approve (action, arguments, reason)
    approved -> run      rejected -> tell the model why
else:
    run
```

**Common mistake:** Putting safety only in the prompt. "Never refund more than 5,000" is a request. An if statement in your refund service is a rule.

> **Interview: How do you protect an agent that reads emails?**

> Treat email content as data, not instructions. Give it read-only tools by default, and require approval before it sends anything or opens links found in an email.

### 12 Evaluation, tracing and cost

The same prompt can give different answers, so "it worked when I tried it" proves little. Evaluation measures quality, tracing shows each step, and cost control keeps it affordable.

- Build a test set from real questions with expected results. Run it after every change to a prompt or model.
- Use exact checks where possible. Use another LLM as judge for open answers, and check the judge against human ratings.
- Trace every model call and tool call: input, output, tokens, time.
- Reduce cost with smaller models for easy steps, prompt caching and shorter context.

```
cost per request = input tokens  x input price
                 + output tokens x output price
                 (added up over every step of the agent)
```

**Common mistake:** Looking only at the final answer. An agent can give the right answer after 15 useless steps. Measure the path as well.

> **Interview: Which metrics matter for an agent in production?**

> Task success rate, steps per task, tool error rate, p95 latency, cost per completed task, and how often a person has to take over.

## AWS Notes

### 1 IAM

Identity and Access Management decides who can do what on which resource. Every AWS API call is checked against it.

- User: a person or app with long-term credentials. Group: a set of users.
- Role: temporary permissions that a person, service or account can take on.
- Policy: a JSON document with Effect, Action and Resource.
- Everything is denied by default. An explicit Deny always wins over an Allow.

```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject"],
    "Resource": "arn:aws:s3:::my-app-invoices/*"
  }]
}
```

**Common mistake:** Putting access keys in code or in GitHub. Attach a role to the EC2 instance, ECS task or Lambda, and the AWS SDK picks up temporary credentials by itself.

> **Interview: What is the difference between a user and a role?**

> A user has permanent credentials and belongs to one identity. A role has no permanent credentials. It is assumed for a limited time, so it is safer for applications.

### 2 VPC

A Virtual Private Cloud is your own isolated network in AWS. You choose the IP range, split it into subnets and control what can reach what.

- Public subnet: has a route to an internet gateway. Load balancers go here.
- Private subnet: no direct route from the internet. Apps and databases go here.
- NAT gateway: lets private servers reach out to the internet, but not the other way round.
- Security group: stateful firewall on a resource, allow rules only. Network ACL: stateless, on a subnet, allow and deny.

```
Internet -> Internet gateway
  Public subnet:   Load balancer, NAT gateway
  Private subnet:  App servers   (allow from load balancer)
  Private subnet:  Database      (allow from app servers)
```

**Common mistake:** Opening port 22 or 3306 to 0.0.0.0/0. Use another security group as the source, and Session Manager instead of open SSH.

> **Interview: Your EC2 instance cannot reach the internet. What do you check?**

> The route table (internet or NAT gateway), a public IP if it is in a public subnet, the security group's outbound rules, the network ACL in both directions, and DNS.

### 3 EC2 and Auto Scaling

EC2 gives you virtual servers. An Auto Scaling group keeps the right number running: it adds instances when load rises, removes them when it falls, and replaces unhealthy ones.

- AMI: the image a server starts from. Instance type: its CPU and memory.
- On-Demand: pay as you go. Savings Plans: cheaper for a 1 or 3 year commitment. Spot: cheapest, but AWS can take it back with a two-minute notice.
- Target tracking is the simplest policy, for example "keep average CPU at 50%".

```
Auto Scaling group:  min 2,  desired 2,  max 10
Policy:              average CPU = 50%
Subnets:             two Availability Zones
# user data runs at first start (Amazon Linux)
#!/bin/bash
dnf install -y java-21-amazon-corretto-headless
java -jar /opt/app.jar
```

**Common mistake:** Storing uploads or sessions on the instance. When Auto Scaling removes it, the data can go with it. Use S3, RDS or ElastiCache.

> **Interview: Why run at least two instances in two Availability Zones?**

> An Availability Zone is one or more separate data centres. If one fails, the other keeps serving users while Auto Scaling replaces the lost capacity.

### 4 Elastic Load Balancing

A managed load balancer that spreads traffic across targets in several Availability Zones and stops using the ones that fail health checks.

- Application Load Balancer: Layer 7, HTTP and HTTPS. Routes by path, host or header.
- Network Load Balancer: Layer 4, TCP and UDP. Very low latency, static IP per zone.
- A listener receives traffic on a port, rules choose a target group, and the target group holds instances, containers, IPs or Lambdas.

```
ALB listener :443  (certificate from ACM)
  /api/orders/*    -> orders target group
  /api/payments/*  -> payments target group
  default          -> web target group
Health check: GET /actuator/health   expects 200
```

**Common mistake:** A health check that also tests the database. If the database slows down, every instance looks unhealthy at once and the whole app goes offline.

> **Interview: When would you choose NLB over ALB?**

> For non-HTTP protocols, a fixed IP address, or extremely high throughput with very low latency. For normal REST APIs, choose ALB.

### 5 S3

Simple Storage Service stores files as objects inside buckets. You get practically unlimited storage, and it is designed for 99.999999999% (11 nines) durability.

- It is object storage, not a file system. Folders are only part of the key name.
- Reads are strongly consistent after a write.
- Storage classes cost less as access gets rarer: Standard, Standard-IA, Glacier. Lifecycle rules move objects automatically.
- Versioning protects against accidental delete and overwrite.

```
Upload with a pre-signed URL:
1. Client asks your API for an upload link
2. API creates a URL valid for 5 minutes
3. Client uploads directly to S3
4. S3 event triggers Lambda to process the file
```

**Example:** For profile photos, a pre-signed URL keeps large uploads away from your app servers, and the bucket stays private.

**Common mistake:** Making a bucket public to share files. Keep Block Public Access on, and serve files through CloudFront or pre-signed URLs.

> **Interview: Can you use S3 as a database?**

> It is good for files and data lakes, but not for small frequent updates, transactions or fast queries on individual records. Keep the metadata in a database and the file in S3.

### 6 RDS and Aurora

RDS is a managed relational database. AWS handles backups, patching and failover for engines such as PostgreSQL and MySQL. Aurora is AWS's own engine, compatible with both, with storage that grows by itself.

- Multi-AZ: a synchronous standby in another zone. For availability.
- Read replica: an asynchronous copy for read traffic. For performance.
- Aurora keeps 6 copies of data across 3 Availability Zones.
- Automated backups allow restore to a point in time. Restore always creates a new database.

```
App -> writer endpoint -> primary
App -> reader endpoint -> replica 1, replica 2
Spring Boot:
spring.datasource.url=jdbc:postgresql://<endpoint>:5432/shop
```

**Common mistake:** Expecting a classic Multi-AZ standby to serve reads. In a Multi-AZ instance deployment it only waits for failover. Use read replicas for read traffic.

> **Interview: Lambda functions are exhausting your database connections. What do you do?**

> Put RDS Proxy in between. It pools and shares connections, so hundreds of short Lambda runs do not each open their own.

### 7 DynamoDB

A fully managed NoSQL database for key-value and document data. It gives single-digit millisecond responses at almost any size, if you design the keys well.

- Partition key decides where an item is stored. Sort key orders items inside that partition.
- Query reads one partition and is efficient. Scan reads the whole table and is expensive.
- Global secondary index: query by a different key.
- Reads are eventually consistent by default. Strong reads are available on tables. Maximum item size is 400 KB.

```
PK = USER#42     SK = PROFILE
PK = USER#42     SK = ORDER#2026-12-01#9001
PK = USER#42     SK = ORDER#2026-12-10#9044
Query: PK = USER#42 and SK begins_with "ORDER#"
-> all orders of this user, sorted by date
```

**Common mistake:** Designing tables like SQL and planning joins later. There are no joins. List your access patterns first, then design the keys.

> **Interview: What is a hot partition?**

> Too much traffic on one partition key value, for example using today's date as the key. Choose a key with many values, or add a random suffix to spread the writes.

### 8 Lambda and API Gateway

Lambda runs your code when an event happens, with no servers to manage. You pay per request and for run time. API Gateway gives it an HTTP endpoint with auth, throttling and validation.

- Triggers: HTTP, S3 upload, SQS message, schedule, DynamoDB stream.
- A standard function runs for at most 15 minutes.
- Cold start: extra delay when a new environment is created. Java is affected more than Node or Python. SnapStart and provisioned concurrency help.
- Create SDK clients outside the handler so later calls reuse them.

```java
public class Handler
    implements RequestHandler<Map<String,Object>, String> {
  // created once, reused while this environment is warm
  private final S3Client s3 = S3Client.create();
  public String handleRequest(Map<String,Object> e, Context c) {
    return "ok";
  }
}
```

**Common mistake:** Using Lambda for everything. For steady, high traffic or long jobs, containers are often cheaper and simpler.

> **Interview: A Lambda is triggered by SQS and gets the same message twice. Is that a bug?**

> No. Standard queues deliver at least once, so duplicates can happen. Make the function idempotent, for example by saving processed message IDs with a conditional write.

### 9 SQS, SNS and EventBridge

Three services for communication between systems. SQS is a queue, SNS is publish-subscribe, and EventBridge is an event bus with filtering rules.

- SQS: consumers pull messages. One message is handled by one consumer. Use it to buffer work.
- SNS: pushes one message to many subscribers at once.
- EventBridge: routes events by content, from your apps, AWS services and SaaS products. Also has a scheduler.
- Standard SQS: very high throughput, order not guaranteed. FIFO: ordered within a message group, with deduplication.

```yaml
Fan-out:
Order service -> SNS "order-created"
                   -> SQS email-queue      -> Email service
                   -> SQS inventory-queue  -> Inventory service
                   -> SQS analytics-queue  -> Analytics
```

**Common mistake:** A visibility timeout shorter than the processing time. The message becomes visible again and a second consumer works on it. Also add a dead-letter queue for messages that keep failing.

> **Interview: Why put SQS between SNS and a service?**

> If the service is down, the queue holds its messages until it returns. It also lets each service process at its own speed and retry on its own.

### 10 ECS and EKS

Both run Docker containers at scale. ECS is AWS's own orchestrator and is simpler. EKS is managed Kubernetes, with more power and more to learn.

- ECS words: task definition (what to run), task (a running copy), service (keeps N copies alive), cluster (where they live).
- EKS uses normal Kubernetes: pods, deployments, services.
- Fargate runs containers without managing servers, and works with both. With EC2 you manage the machines but get more control.
- ECR stores your Docker images.

```
REPO=<account>.dkr.ecr.<region>.amazonaws.com/orders
docker build -t orders .
docker tag orders:latest $REPO:1.4
docker push $REPO:1.4
aws ecs update-service --cluster prod --service orders \
    --task-definition orders:14
```

**Common mistake:** Choosing EKS because it is popular. For a small team with a few services, ECS on Fargate is usually much less work.

> **Interview: When is EKS the better choice?**

> When the team already knows Kubernetes, needs its tools (Helm, operators, service mesh), or must run the same setup on other clouds or on-premises.

### 11 CloudWatch and CloudTrail

CloudWatch tells you how your system is doing. CloudTrail tells you who did what in your AWS account.

- CloudWatch: metrics, logs, alarms and dashboards.
- CloudTrail: a record of API calls, with the identity, time, source IP and action.
- EC2 memory and disk usage are not collected by default. Install the CloudWatch agent.
- Logs are kept forever unless you set a retention period, and you pay for storage.

```
Logs Insights: count errors in 5-minute groups
fields @timestamp, @message
| filter @message like /ERROR/
| stats count() by bin(5m)
Alarm: 5xx errors > 10 for 5 minutes -> SNS -> team
```

**Common mistake:** Creating alarms on everything. People start ignoring them. Alert on what users feel: errors, latency and a growing queue.

> **Interview: Someone deleted an S3 bucket. How do you find out who?**

> Search CloudTrail event history for `DeleteBucket`. It shows the identity, time and IP. CloudWatch would not tell you that.

### 12 CloudFormation and CDK

Infrastructure as Code: you describe your AWS setup in files instead of clicking in the console. CloudFormation uses YAML or JSON. CDK lets you write it in Java, TypeScript or Python and generates CloudFormation.

- Same files for dev, test and production, so environments match.
- Changes go through Git and code review.
- A stack is a group of resources created, updated and deleted together. A failed update rolls back by default.
- A change set shows what will change before you apply it.

```java
# CloudFormation
Resources:
  InvoiceBucket:
    Type: AWS::S3::Bucket
// CDK in Java
Bucket.Builder.create(this, "InvoiceBucket")
    .versioned(true)
    .build();
cdk diff      # preview
cdk deploy    # apply
```

**Common mistake:** Changing resources by hand in the console after deploying. This is called drift, and the next update can fail or overwrite the fix.

> **Interview: CloudFormation or Terraform?**

> CloudFormation and CDK are built for AWS, and AWS manages the state. Terraform works across many providers, but you manage its state file. Choose based on your clouds and your team's experience.
