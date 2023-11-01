## Requirements

You need [Scaleway CLI](https://github.com/scaleway/scaleway-cli) installed on your machine.

You need to have exported `SCW_ACCESS_KEY` and `SCW_SECRET_KEY` environment variables in your shell.

## Initialization

In order to use `scw` CLI tool, you need to first init this. 

Do this with following command for our organization / project.

```
scw init secret-key=$SCW_SECRET_KEY access-key=$SCW_ACCESS_KEY organization-id=98984c8c-8bd3-4067-bad9-1089c6f83962 project-id=98984c8c-8bd3-4067-bad9-1089c6f83962
```