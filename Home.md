Welcome to the lithium wiki! This is a work in progress and will be constantly updated. Below you will find pages to
this wiki but also feel free to view some nice features and information about the package.

## Pages
* [Home](Home)

## Example

#### Shared
You can make a shared package that contains the type definitions for what commands your websockets will implement.

`commands.ts`
```typescript
import {LiCommandRegistryStructure} from "@element-ts/lithium";

export interface MyServerCommands extends LiCommandRegistryStructure {
    changeFavoriteNumber: {
    	param: number;
        return: void;
    };
    getFavoriteColor: {
        param: void;
        return: number;
    };
}

export interface MyClientCommands extends LiCommandRegistryStructure {
    favoriteNumberChanged: {
        param: number;
        return: void;
    };
}
```

#### Server
`server.ts`
```typescript
import {LiServer} from "@element-ts/lithium";
import {MyClientCommands, MyServerCommands} from "./playground-types";

const server: LiServer<MyServerCommands, MyClientCommands> = new LiServer({
    port: 8080,
    debug: true
});

let favoriteNumber: number = 42;

server.implement("getFavoriteColor", async(): Promise<number> => {
    return favoriteNumber;
});

server.implement("changeFavoriteNumber", async(num: number): Promise<void> => {
    favoriteNumber = num;
    await server.broadcast("favoriteNumberChanged", favoriteNumber);
});
```

#### Client
`client.ts`
```typescript
import {LiSocket} from "@element-ts/lithium";
import {MyServerCommands, MyClientCommands} from "./playground-types";

(async (): Promise<void> => {

    const socket: LiSocket<MyClientCommands, MyServerCommands> = await LiSocket.init({
        address: "ws://localhost:8080",
        debug: true
    });

    socket.implement("favoriteNumberChanged", async(num: number): Promise<void> => {
    	console.log(`Favorite number is now: ${num}!`);
        await socket.invoke("changeFavoriteNumber", num + 1);
    });

    await socket.invoke("changeFavoriteNumber", 0);

})().catch((err: any): void => console.error(err));
```

## Features


## About

### Language
All of lithium is written in [TypeScript](https://www.typescriptlang.org). If you do not know how to use TypeScript don't worry. It is completely compatible with JavaScript.

### Why?
I wanted a really easy way to handle web-sockets in my projects and had some free time due to Covid-19.

### Author/Maintainer
My name is [Elijah Cobb](https://elijahcobb.com). I am a computer science student at [Michigan Technological University](https://mtu.edu).