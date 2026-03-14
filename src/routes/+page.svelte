<script lang="ts">
 import { Input } from "$lib/components/ui/input/index.js";
 import * as Card from "$lib/components/ui/card/index.js";
 import { Button } from "$lib/components/ui/button/index.js";
    import { toast } from "svelte-sonner";
    import { Badge } from "$lib/components/ui/badge/index.js";
  import BadgeCheckIcon from "@lucide/svelte/icons/badge-check";

 let inp_count = $state(3);
 let logged_in = $state(false);

 function login() {
     toast("logging in")
     //for (let x =0; x <inp_count;x++ )
     setTimeout(() => logged_in = true, 700)
    }

</script>

<nav class="bg-black p-3 text-white justify-between flex items-center px-12">
    <div>
        ❤️OkCupid
    </div>
    <div>
        <Button variant="green" size="sm" onclick={login}>
            Login
        </Button>
    </div>
</nav>

<div class="min-h-screen min-w-screen flex items-center justify-center bg-gray-500">

<Card.Root class="-my-4 w-full max-w-sm bg-black text-white">
 <Card.Header>
  <Card.Title>Login to Multi Account</Card.Title>
  <Card.Description
   >Add all numbers to login</Card.Description
  >
  <Card.Action>
    <Button variant="outline" onclick={() => inp_count++}>+ Add Number</Button>
  </Card.Action>
 </Card.Header>
 <Card.Content>
  <form>
   <div class="flex flex-col gap-6 h-60 overflow-scroll  justify-center">
{#each Array(inp_count) as _, x}
    <div class="grid gap-2">
        {#if logged_in}
        <Badge variant="secondary" class="bg-green-500 text-white dark:bg-green-600">
          <BadgeCheckIcon />
          Logged in
        </Badge>
        {/if}
     <Input id="email" type="email" placeholder={"Number " + x} required />
    </div>
    {/each}
   </div>
  </form>
 </Card.Content>
</Card.Root>

</div>
