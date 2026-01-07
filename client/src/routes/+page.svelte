<script>
  import PocketBase from 'pocketbase';

  const pb = new PocketBase('http://127.0.0.1:8090');


  async function getRecords() {
    const records = await pb.collection('example').getList(1, 50);
    console.log(records);
    return records.items;
  }

</script>

<h1>Welcome to SvelteKit</h1>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>

{#await getRecords() then records}
  <h2>Records from PocketBase:</h2>
  <div class="grid grid-cols-6 items-center gap-4 flex-wrap p-6">
    {#each records as record(record.id)}
      {@const example =JSON.parse(JSON.stringify(record))}
      <div class="border border-black p-4 size-fit">
          <li>{example.id}</li>
          <li>{example.value}</li>
          <button class="bg-red-600 text-white px-4 py-1 mt-3"
            onclick="{async () => {
              await pb.collection('example').delete(example.id);
            }}">
              Delete
          </button>
      </div>
    {/each}

    <button class="bg-blue-600 text-white px-4 py-1 mt-3"
    onclick="{async () => {
      await pb.collection('example').create({ value: 'New Item' });
    }}">Add Item</button>
  </div>
{:catch error}
  <p>Error loading records: {error.message}</p>
{/await}
