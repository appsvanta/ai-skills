# Backend Message Queue Templates

## `src/mq/queues/queue-names.ts`
```typescript
export enum QueueName {
	SendEmail = 'SendEmail',
	SendPushNotification = 'SendPushNotification',
	ScheduledNotifications = 'ScheduledNotifications',
}
```

## `src/mq/queues/send-email/send-email-msg.ts`
```typescript
export interface SendEmailMsg {
	to: string | string[]
	subject: string
	html: string
	from?: string
}
```

## `src/mq/queues/send-email/send-email-queue.ts`
```typescript
import { Queue } from 'bullmq'
import { config } from '../../../config/config'
import type { RequestContext } from '../../../core/RequestContext'
import type { JobEnvelope } from '../../../core/TracedJob'
import { enqueueJob } from '../../../core/TracedJob'
import { QueueName } from '../queue-names'
import type { SendEmailMsg } from './send-email-msg'

export const sendEmailQueue = new Queue<JobEnvelope<SendEmailMsg>>(QueueName.SendEmail, {
	connection: config.bullMq.connection,
})

export async function enqueueSendEmail(context: RequestContext, msg: SendEmailMsg): Promise<string> {
	return enqueueJob(context, {
		queue: sendEmailQueue,
		name: 'SendEmail',
		payload: msg,
		opts: {
			attempts: 3,
			backoff: { type: 'exponential', delay: 5000 },
			removeOnComplete: { age: 86400 },
			removeOnFail: { age: 604800 },
		},
	})
}
```

## `src/mq/queues/send-push-notification/send-push-notification-msg.ts`
```typescript
export interface SendPushNotificationMsg {
	triggeredByUserId: string
	recipientUserIds: string[]
	notificationType: string
	title: string
	body: string
	imageUrl?: string
	data?: Record<string, any>
}
```

## `src/mq/queues/send-push-notification/send-push-notification-queue.ts`
```typescript
import { Queue } from 'bullmq'
import { config } from '../../../config/config'
import type { RequestContext } from '../../../core/RequestContext'
import type { JobEnvelope } from '../../../core/TracedJob'
import { enqueueJob } from '../../../core/TracedJob'
import { QueueName } from '../queue-names'
import type { SendPushNotificationMsg } from './send-push-notification-msg'

export const sendPushNotificationQueue = new Queue<JobEnvelope<SendPushNotificationMsg>>(QueueName.SendPushNotification, {
	connection: config.bullMq.connection,
})

export async function enqueueSendPushNotification(
	context: RequestContext,
	msg: SendPushNotificationMsg,
	options?: { delayMs?: number },
): Promise<string> {
	const jobId = await enqueueJob(context, {
		queue: sendPushNotificationQueue,
		name: 'SendPushNotification',
		payload: msg,
		opts: {
			attempts: 3,
			backoff: { type: 'exponential', delay: 5000 },
			removeOnComplete: { age: 86400 },
			removeOnFail: { age: 604800 },
			...(options?.delayMs ? { delay: options.delayMs } : {}),
		},
	})

	context.logger.info('Enqueued push notification', {
		jobId,
		notificationType: msg.notificationType,
		recipientCount: msg.recipientUserIds.length,
		delayMs: options?.delayMs,
	})

	return jobId
}
```

## `src/mq/queues/scheduled-notifications/scheduled-notifications-msg.ts`
```typescript
export interface ScheduledNotificationsMsg {
	triggeredAt: number
}
```

## `src/mq/queues/scheduled-notifications/scheduled-notifications-queue.ts`
```typescript
import { Queue } from 'bullmq'
import { config } from '../../../config/config'
import { logger } from '../../../logger'
import { QueueName } from '../queue-names'
import type { ScheduledNotificationsMsg } from './scheduled-notifications-msg'

export const scheduledNotificationsQueue = new Queue<ScheduledNotificationsMsg>(QueueName.ScheduledNotifications, {
	connection: config.bullMq.connection,
})

/**
 * Initializes the repeatable hourly cron job for scheduled notifications.
 * Uses upsertJobScheduler which is idempotent — safe to call on every startup.
 */
export async function initScheduledNotificationsCron(): Promise<void> {
	await scheduledNotificationsQueue.upsertJobScheduler(
		'hourly-notification-scheduler',
		{ pattern: '0 * * * *' }, // Every hour at minute 0
		{
			name: 'ScheduledNotifications',
			data: { triggeredAt: Date.now() },
			opts: {
				attempts: 1,
				removeOnComplete: { age: 86400 },
				removeOnFail: { age: 604800 },
			},
		},
	)
	logger.info('Scheduled notifications cron initialized (hourly)')
}
```

## `src/mq/workers/send-push-notification-worker.ts`
```typescript
import { ulid } from 'ulid'
import { redisClient } from '../../clients/redis-client'
import { config } from '../../config/config'
import { ResponseCode } from '../../core/core'
import { createTracedWorker } from '../../core/TracedJob'
import { dbManager } from '../../db/db'
import { createRequestContextForWorker } from '../../helpers/request-context-helper'
import { SendPushNotificationUseCase } from '../../use-cases/notifications/send-push-notification/use-case'
import { QueueName } from '../queues/queue-names'
import type { SendPushNotificationMsg } from '../queues/send-push-notification/send-push-notification-msg'

export const sendPushNotificationWorker = createTracedWorker<SendPushNotificationMsg, string>(
	QueueName.SendPushNotification,
	async (data, job, originRequestId) => {
		const ctx = await createRequestContextForWorker({
			userId: data.triggeredByUserId,
			originRequestId,
			db: dbManager.getDb(),
			redisClient,
		})

		const jobId = job.id ?? ulid()
		ctx.logger.info(`Start working on job: ${jobId}`, { status: 'INIT' })

		try {
			const useCase = new SendPushNotificationUseCase(data)
			const resp = await useCase.execute(ctx)
			if (!resp.success) {
				ctx.logger.error(`Error on job: ${jobId}`, { status: 'ERRORED', err: resp.message })
				throw new Error(resp.message)
			}
			ctx.logger.info(`Finish working on job: ${jobId}`, { status: 'COMPLETE' })
			return ResponseCode.ok
		} catch (error) {
			ctx.logger.error(`Error on job: ${jobId}`, { status: 'ERRORED', err: error })
			throw error
		}
	},
	{ connection: config.bullMq.connection, autorun: false },
)
```

## `src/mq/workers/scheduled-notifications-worker.ts`
```typescript
import { ulid } from 'ulid'
import { redisClient } from '../../clients/redis-client'
import { config } from '../../config/config'
import { ResponseCode } from '../../core/core'
import { createTracedWorker } from '../../core/TracedJob'
import { dbManager } from '../../db/db'
import { createRequestContextForWorker } from '../../helpers/request-context-helper'
import { ProcessScheduledNotificationsUseCase } from '../../use-cases/notifications/process-scheduled/use-case'
import { QueueName } from '../queues/queue-names'
import type { ScheduledNotificationsMsg } from '../queues/scheduled-notifications/scheduled-notifications-msg'

// System user ID for scheduled jobs — override with a real user or remove userId requirement
const SYSTEM_USER_ID = 'system'

export const scheduledNotificationsWorker = createTracedWorker<ScheduledNotificationsMsg, string>(
	QueueName.ScheduledNotifications,
	async (data, job, originRequestId) => {
		// Note: scheduled notifications run in system context, not tied to a specific user.
		// If your app has a system/admin user, use that userId here.
		const ctx = await createRequestContextForWorker({
			userId: SYSTEM_USER_ID,
			originRequestId,
			db: dbManager.getDb(),
			redisClient,
		})

		const jobId = job.id ?? ulid()
		ctx.logger.info(`Processing scheduled notifications: ${jobId}`, { triggeredAt: data.triggeredAt })

		try {
			const useCase = new ProcessScheduledNotificationsUseCase({ triggeredAt: data.triggeredAt })
			const resp = await useCase.execute(ctx)
			if (!resp.success) {
				ctx.logger.error(`Scheduled notifications job failed: ${jobId}`, { err: resp.message })
				throw new Error(resp.message)
			}
			ctx.logger.info(`Scheduled notifications job complete: ${jobId}`)
			return ResponseCode.ok
		} catch (error) {
			ctx.logger.error(`Scheduled notifications error: ${jobId}`, { err: error })
			throw error
		}
	},
	{ connection: config.bullMq.connection, autorun: false },
)
```

## `src/mq/workers/worker.ts`
```typescript
import { logger } from '../../logger'
import { scheduledNotificationsWorker } from './scheduled-notifications-worker'
import { sendPushNotificationWorker } from './send-push-notification-worker'

export async function startWorkers() {
	logger.info('Starting BullMQ workers')
	sendPushNotificationWorker.run()
	logger.info('Push notification worker started')
	scheduledNotificationsWorker.run()
	logger.info('Scheduled notifications worker started')
}

export async function shutdownWorkers() {
	logger.info('Shutting down BullMQ workers')
	await sendPushNotificationWorker.close()
	await scheduledNotificationsWorker.close()
	logger.info('All workers stopped')
}
```

## `src/mq/create-board.ts`
```typescript
import { createBullBoard } from '@bull-board/api'
import { BullMQAdapter } from '@bull-board/api/bullMQAdapter'
import { HonoAdapter } from '@bull-board/hono'
import { serveStatic } from '@hono/node-server/serve-static'
import { Hono } from 'hono'
import { scheduledNotificationsQueue } from './queues/scheduled-notifications/scheduled-notifications-queue'
import { sendEmailQueue } from './queues/send-email/send-email-queue'
import { sendPushNotificationQueue } from './queues/send-push-notification/send-push-notification-queue'

export async function registerBullMqUI(app: Hono, uiPath: string) {
	const serverAdapter = new HonoAdapter(serveStatic)

	createBullBoard({
		queues: [
			new BullMQAdapter(sendEmailQueue),
			new BullMQAdapter(sendPushNotificationQueue),
			new BullMQAdapter(scheduledNotificationsQueue),
		],
		serverAdapter,
	})

	serverAdapter.setBasePath(uiPath)
	app.route(uiPath, serverAdapter.registerPlugin())
}
```
