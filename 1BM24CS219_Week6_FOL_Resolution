# Knowledge Base in CNF
kb = [
    (("Owns", "A", "T1"),),
    (("Miss## Week-6: FOL Resolution – Complete Python Code

**File name:** `USN_Week6_FOL_Resolution.py`

```python
from collections import deque
from itertools import count

# Knowledge Base in CNF
kb = [
    [("Owns", "A", "T1")],
    [("Missile", "T1")],
    [("American", "Robert")],
    [("Enemy", "A", "America")],

    # Rule 1
    [("Weapon", "?x"), ("~Missile", "?x")],

    # Rule 2
    [("Hostile", "?x"), ("~Enemy", "?x", "America")],

    # Rule 3
    [("Sells", "Robert", "?x", "A"),
     ("~Missile", "?x"), ("~Owns", "A", "?x")],

    # Rule 4
    [("Criminal", "?x"),
     ("~American", "?x"), ("~Weapon", "?y"),
     ("~Sells", "?x", "?y", "?z"), ("~Hostile", "?z")]
]

# Query
query = ("Criminal", "Robert")

counter = count()


def is_variable(x):
    return x.startswith("?")


def substitute(x, subs):
    while x in subs:
        x = subs[x]
    return x


def unify(a, b):
    subs = {}

    if len(a) != len(b):
        return None

    for x, y in zip(a, b):
        x = substitute(x, subs)
        y = substitute(y, subs)

        if x == y:
            continue

        if is_variable(x):
            subs[x] = y
        elif is_variable(y):
            subs[y] = x
        else:
            return None

    return subs


# Rename variables to avoid conflicts
def rename(clause):
    n = str(next(counter))

    return [
        (literal[0],) + tuple(
            x + "_" + n if is_variable(x) else x
            for x in literal[1:]
        )
        for literal in clause
    ]


def display(clause):
    if not clause:
        return "Empty Clause"

    return " OR ".join(
        literal[0] + "(" + ",".join(literal[1:]) + ")"
        for literal in clause
    )


def resolution(kb, query):

    # Negate the query
    negated_query = ("~" + query[0],) + query[1:]

    queue = deque([([negated_query], [])])

    while queue:
        clause, path = queue.popleft()

        # Empty clause indicates contradiction
        if not clause:
            for step in path:
                print("Resolved:", display(step))
            return True

        literal = clause[0]

        for original in kb:
            rule = rename(original)
            head = rule[0]

            # Check complementary literals
            if literal[0] != "~" + head[0]:
                continue

            subs = unify(literal[1:], head[1:])

            if subs is not None:

                # Generate resolvent
                remaining = clause[1:] + rule[1:]

                resolvent = [
                    (term[0],) + tuple(
                        substitute(x, subs)
                        for x in term[1:]
                    )
                    for term in remaining
                ]

                queue.append(
                    (resolvent, path + [resolvent])
                )

    return False


print("Knowledge Base:")

for clause in kb:
    print(display(clause))

print("\nQuery:", display([query]))
print("\nResolution Steps:")

if resolution(kb, query):
    print("\nContradiction obtained!")
    print("Robert is a Criminal - SUCCESS!")
else:
    print("\nQuery Failed!")
