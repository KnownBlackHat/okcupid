<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
    import { Toaster } from '$lib/components/ui/sonner';
	let { children } = $props();
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>

<Toaster
  toastOptions={{
    style: "background: rgba(202,138,4,0.85); color: white; border: 1px solid rgba(234,179,8,0.6);"
  }}
/>


{@render children()}

