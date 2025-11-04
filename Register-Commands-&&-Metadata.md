Run the registration scripts when you deploy (manually or via a CI step). You can call `registerCommands` without arguments if you want to preload the commands directory automatically.

```ts
// scripts/register.ts
import { MiniInteraction,
	// RoleConnectionMetadataTypes
 } from "mini-interaction";

const mini = new MiniInteraction({
	applicationId: process.env.DISCORD_APPLICATION_ID!,
	publicKey: process.env.DISCORD_APP_PUBLIC_KEY!,
});

await mini.registerCommands(process.env.DISCORD_BOT_TOKEN!);

/* Still at work
await mini.registerMetadata(process.env.DISCORD_BOT_TOKEN!, [
	{
		key: "coins",
		name: "Coins",
		description: "Number of coins collected",
		type: RoleConnectionMetadataTypes.IntegerGreaterThanOrEqual,
	},
]);
*/

console.log("Registration complete!");
```