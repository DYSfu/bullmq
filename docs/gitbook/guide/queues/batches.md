# Working with batches

BullMQ has more than one API that can be described as batching. The right choice
depends on whether you want to add many jobs at once or process many jobs in one
worker callback.

| Use case                                             | API                                                |
| ---------------------------------------------------- | -------------------------------------------------- |
| Add several independent jobs to one queue atomically | [`Queue.addBulk`](adding-bulks.md)                 |
| Add several flows atomically                         | [`FlowProducer.addBulk`](../flows/adding-bulks.md) |
| Process several jobs in a single worker callback     | [BullMQ Pro batches](../../bullmq-pro/batches.md)  |

## Adding jobs in bulk

Use `Queue.addBulk` when you need to enqueue multiple jobs in one atomic
operation. Either all jobs are added, or none of them are added.

```typescript
import { Queue } from 'bullmq';

const queue = new Queue('paint');

await queue.addBulk([
  { name: 'paint', data: { color: 'red' } },
  { name: 'paint', data: { color: 'blue' } },
  { name: 'paint', data: { color: 'green' } },
]);
```

This is useful for producers that already have a list of work items and want to
avoid one Redis roundtrip per job. See [Adding jobs in bulk](adding-bulks.md)
for the full guide.

## Adding flows in bulk

Use `FlowProducer.addBulk` when each unit of work is a flow with parent-child
dependencies, and you want to add multiple flows atomically.

```typescript
import { FlowProducer } from 'bullmq';

const flowProducer = new FlowProducer();

await flowProducer.addBulk([
  {
    name: 'resize-image',
    queueName: 'images',
    data: { imageId: '1' },
    children: [
      {
        name: 'write-thumbnail',
        queueName: 'images',
        data: { imageId: '1', size: 'small' },
      },
    ],
  },
]);
```

See [Adding flows in bulk](../flows/adding-bulks.md) for a complete example.

## Processing jobs in batches

`addBulk` and `FlowProducer.addBulk` only control how jobs are added. Workers in
the open-source package still process jobs one at a time.

If your processor needs to receive several jobs in the same callback, use
[BullMQ Pro batches](../../bullmq-pro/batches.md). Pro batches let a `WorkerPro`
fetch up to `batch.size` jobs and expose them through `job.getBatch()`.

```typescript
const worker = new WorkerPro(
  'paint',
  async job => {
    const batch = job.getBatch();

    for (const batchedJob of batch) {
      await processPaintJob(batchedJob);
    }
  },
  {
    connection,
    batch: { size: 10 },
  },
);
```

For UI updates, progress bars, or dashboards that need to react while jobs are
running, combine batching with [`QueueEvents`](../events/README.md) so one
process can listen to job lifecycle events emitted by all workers.

## Choosing an approach

- Use `Queue.addBulk` for faster, atomic enqueueing into a single queue.
- Use `FlowProducer.addBulk` when the batch is made of flows and dependencies.
- Use BullMQ Pro batches when worker-side batch processing is the requirement.
- Use `QueueEvents` when another process needs real-time updates about those
  jobs after they have been enqueued.
