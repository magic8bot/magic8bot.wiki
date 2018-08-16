## Linux

## macOS

## Windows

## Docker

1. Install [docker-compose](https://docs.docker.com/compose/install/#prerequisites) if you dont have it already
2. Download or clone magic8bot to your machine
3. Copy `src/conf.sample.ts` to `src/conf.ts`
4. In `src/conf.ts` change `mongoconf` host from `localhost` to `mongodb`
5. From the root of the repo directory, execute the `make up` command as described below