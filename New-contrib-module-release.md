1. Create a new release tag in local git and pust it

```
git tag 8.x-1.0-rc1
git push origin tag 8.x-1.0-rc1
```

2. Create a new release for ddo project and generate release not like 

```
~/bin/drupalorg rn 8.x-1.0-beta5 8.x-1.0-rc1
```

If you need to calculate number of commits between two release tags do

```
git log --pretty=oneline 8.x-1.0-beta5..8.x-1.0-rc1 | wc -l
```

## Resources
- https://github.com/mglaman/drupalorg-cli