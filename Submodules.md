## Adding

It's really simple to [add more submodules](https://github.com/blog/2104-working-with-submodules) when needed!

In the root of the repository, just do this:

```
git submodule add https://github.com/bearword/bearword_blog bearword_blog
git submodule update --init --recursive
```

Then `commit -m "message"`, and `push`!

## Updating

In the root of the repository, just do this:

```
git pull --recurse-submodules
git add -A
```

Then `commit -m "message"`, and `push`!
