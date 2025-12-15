# Registering

Registering split into three pieces; commands, components and linked roles. You do need to create an instance for app. 

```ts
import { MiniInteraction } from "@minesa-org/mini-interaction";

export const mini = new MiniInteraction({
	applicationId: process.env.DISCORD_APPLICATION_ID!,
	publicKey: process.env.DISCORD_APP_PUBLIC_KEY!,
});
```

## Registering Linked Role Connection Metadata

Registering linked roles also possible with mini-interaction. It is so easy to integration either!

```ts
/* 
*  @file api/interactions.ts
*/
await mini.registerMetadata(process.env.DISCORD_BOT_TOKEN!, [
	{
		key: "is_mini",
		name: "Mini Member?",
		description: "Is the member a mini user?",
		type: RoleConnectionMetadataTypes.BooleanEqual,
	},
]);
```

---

## Registering App Commands

Run the registration scripts when you deploy (manually or via a CI step). You can call `registerCommands` without arguments if you want to preload the commands directory automatically.

```ts
/* 
*  @file scripts/register.ts
*/
await mini.registerCommands(process.env.DISCORD_BOT_TOKEN!);

console.log("Registration complete!");
```