# Backend Use Case Templates

All use cases follow: `schema.ts` (Zod request/response) + `use-case.ts` (extends UseCase) + `routes.ts` (RouteRegisterer).
All routes are **POST only** by convention.

## `src/use-cases/router-v1.ts`
```typescript
import { Hono } from 'hono'
import { authRouter } from './auth/routes'
import { filesRouter } from './files/routes'
import { healthRouter } from './health/routes'
import { notificationsRouter } from './notifications/routes'
import { pushTokensRouter } from './push-tokens/routes'
import { usersRouter } from './users/routes'

export const routerV1 = new Hono()

routerV1.route('/health', healthRouter)
routerV1.route('/auth', authRouter)
routerV1.route('/users', usersRouter)
routerV1.route('/files', filesRouter)
routerV1.route('/notifications', notificationsRouter)
routerV1.route('/push-tokens', pushTokensRouter)
```

---

## HEALTH

### `src/use-cases/health/routes.ts`
```typescript
import { Hono } from 'hono'
import { createRouteHandler } from '../../core/RouteHandler'
import { HealthUseCase } from './healthz/use-case'

export const healthRouter = new Hono()
healthRouter.get('/', createRouteHandler(HealthUseCase))
```

### `src/use-cases/health/healthz/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'

export class HealthUseCase extends UseCase<unknown, { status: string; timestamp: number }> {
	async execute(_context: RequestContext): Promise<Result<{ status: string; timestamp: number }>> {
		return Result.ok('OK', { status: 'ok', timestamp: Date.now() })
	}
}
```

---

## AUTH

### `src/use-cases/auth/routes.ts`
```typescript
import { RouteRegisterer } from '../../core/RouteRegisterer'
import { AnonymousLoginRequestSchema } from './anonymous/schema'
import { AnonymousLoginUseCase } from './anonymous/use-case'
import { ConvertUserRequestSchema } from './convert/schema'
import { ConvertUserUseCase } from './convert/use-case'
import { LoginSchema } from './login/schema'
import { LoginUseCase } from './login/use-case'
import { MeSchema } from './me/schema'
import { MeUseCase } from './me/use-case'
import { VerifyLoginSchema } from './verify/schema'
import { VerifyLoginUseCase } from './verify/use-case'

const registerer = new RouteRegisterer({ tag: 'Auth' })

registerer.register('/anonymous', {
	openapi: { summary: 'Anonymous login', description: 'Login anonymously using a device ID' },
	useCase: AnonymousLoginUseCase,
	requestSchema: AnonymousLoginRequestSchema,
})
registerer.register('/login', {
	openapi: { summary: 'Send login code', description: 'Sends a 6-digit verification code to the provided email' },
	useCase: LoginUseCase,
	requestSchema: LoginSchema,
})
registerer.register('/verify', {
	openapi: { summary: 'Verify login code', description: 'Verifies the 6-digit code for passwordless login' },
	useCase: VerifyLoginUseCase,
	requestSchema: VerifyLoginSchema,
})
registerer.register('/convert', {
	openapi: { summary: 'Convert anonymous user', description: 'Convert anonymous account to email account' },
	useCase: ConvertUserUseCase,
	requestSchema: ConvertUserRequestSchema,
})
registerer.register('/me', {
	openapi: { summary: 'Get current user', description: 'Returns the authenticated user. Requires valid session.' },
	useCase: MeUseCase,
	requestSchema: MeSchema,
})

export const authRouter = registerer.router()
```

### `src/use-cases/auth/anonymous/schema.ts`
```typescript
import { z } from 'zod'
import { userSchema } from '../../../db/data-models/users'

export const AnonymousLoginRequestSchema = z.object({
	anonymousId: z.string(),
})

export const AnonymousLoginResponseSchema = z.object({
	sessionId: z.string(),
	user: userSchema,
})

export type AnonymousLoginRequest = z.infer<typeof AnonymousLoginRequestSchema>
export type AnonymousLoginResponse = z.infer<typeof AnonymousLoginResponseSchema>
```

### `src/use-cases/auth/anonymous/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { User } from '../../../db/data-models/users'
import { AnonymousLoginRequest, AnonymousLoginResponse } from './schema'

export class AnonymousLoginUseCase extends UseCase<AnonymousLoginRequest, AnonymousLoginResponse> {
	async execute(context: RequestContext): Promise<Result<AnonymousLoginResponse>> {
		const { userAuthDao, userDao } = context.appDAOs
		const { sessionManager } = context.appServices
		const { anonymousId } = this.request

		let userAuth = await userAuthDao.findByAnonymousId(anonymousId)
		let user: User | null = null

		if (userAuth) {
			user = await userDao.findById(userAuth.userId)
			if (!user) return Result.unknown<AnonymousLoginResponse>('User not found')
		} else {
			user = await userDao.create({ name: 'Guest', notificationSettings: { enabled: true, maxPerDay: 1, quietHours: { start: '22:00', end: '08:00' } }, privacySettings: {} })
			await userAuthDao.create({ userId: user.id, anonymousId })
		}

		const session = await sessionManager.createSession({ userId: user.id })
		return Result.ok('Anonymous login successful', { sessionId: session.sessionId, user })
	}
}
```

### `src/use-cases/auth/login/schema.ts`
```typescript
import { z } from 'zod'

export const LoginSchema = z.object({
	email: z.string().email(),
})
export const LoginResponseSchema = z.object({ sent: z.boolean() })
export type LoginRequest = z.infer<typeof LoginSchema>
export type LoginResponse = z.infer<typeof LoginResponseSchema>
```

### `src/use-cases/auth/login/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { LoginRequest, LoginResponse } from './schema'

export class LoginUseCase extends UseCase<LoginRequest, LoginResponse> {
	async execute(context: RequestContext): Promise<Result<LoginResponse>> {
		const { email } = this.request
		const { emailService, tokenManager } = context.appServices

		// Generate verification code
		const code = await tokenManager.createVerificationCode(`login:${email}`)

		// Send email
		await emailService.sendVerificationCode(email, code)

		context.logger.info('Login code sent', { email })
		return Result.ok('Verification code sent', { sent: true })
	}
}
```

### `src/use-cases/auth/verify/schema.ts`
```typescript
import { z } from 'zod'
import { userSchema } from '../../../db/data-models/users'

export const VerifyLoginSchema = z.object({
	email: z.string().email(),
	code: z.string().length(6),
})
export const VerifyLoginResponseSchema = z.object({ sessionId: z.string(), user: userSchema, isNewUser: z.boolean() })
export type VerifyLoginRequest = z.infer<typeof VerifyLoginSchema>
export type VerifyLoginResponse = z.infer<typeof VerifyLoginResponseSchema>
```

### `src/use-cases/auth/verify/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { User } from '../../../db/data-models/users'
import { VerifyLoginRequest, VerifyLoginResponse } from './schema'

export class VerifyLoginUseCase extends UseCase<VerifyLoginRequest, VerifyLoginResponse> {
	async execute(context: RequestContext): Promise<Result<VerifyLoginResponse>> {
		const { userAuthDao, userDao } = context.appDAOs
		const { tokenManager, sessionManager } = context.appServices
		const { email, code } = this.request

		const valid = await tokenManager.verifyCode(`login:${email}`, code)
		if (!valid) return Result.badRequest<VerifyLoginResponse>('Invalid or expired verification code')

		let userAuth = await userAuthDao.findByEmail(email)
		let user: User | null = null
		let isNewUser = false

		if (userAuth) {
			user = await userDao.findById(userAuth.userId)
			if (!user) return Result.unknown<VerifyLoginResponse>('User not found')
			await userAuthDao.update(userAuth.id, { lastLoginAt: Date.now() })
		} else {
			user = await userDao.create({ name: email.split('@')[0], email, notificationSettings: { enabled: true, maxPerDay: 1, quietHours: { start: '22:00', end: '08:00' } }, privacySettings: {} })
			await userAuthDao.create({ userId: user.id, email })
			isNewUser = true
		}

		const session = await sessionManager.createSession({ userId: user.id })
		return Result.ok('Login successful', { sessionId: session.sessionId, user, isNewUser })
	}
}
```

### `src/use-cases/auth/convert/schema.ts`
```typescript
import { z } from 'zod'

export const ConvertUserRequestSchema = z.object({
	email: z.string().email(),
})
export const ConvertUserResponseSchema = z.object({ sent: z.boolean() })
export type ConvertUserRequest = z.infer<typeof ConvertUserRequestSchema>
export type ConvertUserResponse = z.infer<typeof ConvertUserResponseSchema>
```

### `src/use-cases/auth/convert/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { ConvertUserRequest, ConvertUserResponse } from './schema'

export class ConvertUserUseCase extends UseCase<ConvertUserRequest, ConvertUserResponse> {
	async execute(context: RequestContext): Promise<Result<ConvertUserResponse>> {
		if (!context.isAuthenticated) return Result.unauthenticated<ConvertUserResponse>('Must be logged in')
		const { userAuthDao } = context.appDAOs
		const { tokenManager, emailService } = context.appServices
		const { email } = this.request

		const existingAuth = await userAuthDao.findByEmail(email)
		if (existingAuth) return Result.alreadyExists<ConvertUserResponse>('Email already in use')

		const code = await tokenManager.createVerificationCode(`convert:${email}`)
		await emailService.sendVerificationCode(email, code)

		return Result.ok('Verification code sent', { sent: true })
	}
}
```

### `src/use-cases/auth/me/schema.ts`
```typescript
import { z } from 'zod'
import { userSchema } from '../../../db/data-models/users'

export const MeSchema = z.object({})
export const MeResponseSchema = z.object({ user: userSchema })
export type MeRequest = z.infer<typeof MeSchema>
export type MeResponse = z.infer<typeof MeResponseSchema>
```

### `src/use-cases/auth/me/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { MeRequest, MeResponse } from './schema'

export class MeUseCase extends UseCase<MeRequest, MeResponse> {
	async execute(context: RequestContext): Promise<Result<MeResponse>> {
		if (!context.isAuthenticated) return Result.unauthenticated<MeResponse>('Not authenticated')
		const user = await context.appDAOs.userDao.findById(context.metadata.userId!)
		if (!user) return Result.notFound<MeResponse>('User not found')
		return Result.ok('User retrieved', { user })
	}
}
```

---

## USERS

### `src/use-cases/users/routes.ts`
```typescript
import { RouteRegisterer } from '../../core/RouteRegisterer'
import { UpdateNotificationSettingsSchema } from './update-notification-settings/schema'
import { UpdateNotificationSettingsUseCase } from './update-notification-settings/use-case'
import { UpdateProfileRequestSchema } from './update-profile/schema'
import { UpdateProfileUseCase } from './update-profile/use-case'

const registerer = new RouteRegisterer({ tag: 'Users' })

registerer.register('/update-profile', {
	openapi: { summary: 'Update user profile' },
	useCase: UpdateProfileUseCase,
	requestSchema: UpdateProfileRequestSchema,
})
registerer.register('/update-notification-settings', {
	openapi: { summary: 'Update notification settings' },
	useCase: UpdateNotificationSettingsUseCase,
	requestSchema: UpdateNotificationSettingsSchema,
})

export const usersRouter = registerer.router()
```

### `src/use-cases/users/update-profile/schema.ts`
```typescript
import { z } from 'zod'
import { userSchema } from '../../../db/data-models/users'

export const UpdateProfileRequestSchema = z.object({
	name: z.string().min(1).max(100).optional(),
	photoUrl: z.string().url().optional(),
})
export const UpdateProfileResponseSchema = z.object({ user: userSchema })
export type UpdateProfileRequest = z.infer<typeof UpdateProfileRequestSchema>
export type UpdateProfileResponse = z.infer<typeof UpdateProfileResponseSchema>
```

### `src/use-cases/users/update-profile/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { UpdateProfileRequest, UpdateProfileResponse } from './schema'

export class UpdateProfileUseCase extends UseCase<UpdateProfileRequest, UpdateProfileResponse> {
	async execute(context: RequestContext): Promise<Result<UpdateProfileResponse>> {
		if (!context.isAuthenticated) return Result.unauthenticated<UpdateProfileResponse>('Not authenticated')
		const updated = await context.appDAOs.userDao.update(context.metadata.userId!, this.request)
		if (!updated) return Result.notFound<UpdateProfileResponse>('User not found')
		return Result.ok('Profile updated', { user: updated })
	}
}
```

### `src/use-cases/users/update-notification-settings/schema.ts`
```typescript
import { z } from 'zod'
import { notificationSettingsSchema, userSchema } from '../../../db/data-models/users'

export const UpdateNotificationSettingsSchema = z.object({
	settings: notificationSettingsSchema.partial(),
})
export const UpdateNotificationSettingsResponseSchema = z.object({ user: userSchema })
export type UpdateNotificationSettingsRequest = z.infer<typeof UpdateNotificationSettingsSchema>
export type UpdateNotificationSettingsResponse = z.infer<typeof UpdateNotificationSettingsResponseSchema>
```

### `src/use-cases/users/update-notification-settings/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { UpdateNotificationSettingsRequest, UpdateNotificationSettingsResponse } from './schema'

export class UpdateNotificationSettingsUseCase extends UseCase<UpdateNotificationSettingsRequest, UpdateNotificationSettingsResponse> {
	async execute(context: RequestContext): Promise<Result<UpdateNotificationSettingsResponse>> {
		if (!context.isAuthenticated) return Result.unauthenticated<UpdateNotificationSettingsResponse>('Not authenticated')
		const user = await context.appDAOs.userDao.findById(context.metadata.userId!)
		if (!user) return Result.notFound<UpdateNotificationSettingsResponse>('User not found')

		const updated = await context.appDAOs.userDao.update(user.id, {
			notificationSettings: { ...user.notificationSettings, ...this.request.settings },
		})
		if (!updated) return Result.notFound<UpdateNotificationSettingsResponse>('User not found')
		return Result.ok('Notification settings updated', { user: updated })
	}
}
```

---

## FILES

### `src/use-cases/files/routes.ts`
```typescript
import { RouteRegisterer } from '../../core/RouteRegisterer'
import { UploadFileUseCase } from './upload/use-case'

const registerer = new RouteRegisterer({ tag: 'Files' })

registerer.registerRaw('/upload', {
	openapi: { summary: 'Upload a file', description: 'Uploads a base64-encoded file to object storage and creates a file record.' },
	useCase: UploadFileUseCase,
})

export const filesRouter = registerer.router()
```

### `src/use-cases/files/upload/use-case.ts`
```typescript
import { HonoRequest } from 'hono'
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCaseRaw } from '../../../core/UseCaseRaw'
import { FileStatus } from '../../../db/data-models/files'
import { ulid } from 'ulid'

export class UploadFileUseCase extends UseCaseRaw<{ fileId: string; url?: string }> {
	async execute(context: RequestContext): Promise<Result<{ fileId: string; url?: string }>> {
		if (!context.isAuthenticated) return Result.unauthenticated('Not authenticated')

		try {
			const body = await this.request.json() as { data: string; name?: string; mimeType?: string }
			if (!body.data) return Result.badRequest('Missing file data')

			// Create the file record
			const file = await context.appDAOs.fileDao.create({
				sourceType: body.mimeType ?? 'application/octet-stream',
				bucket: 'uploads', // configure your bucket name here
				name: body.name,
				ext: body.name?.split('.').pop(),
				createdBy: context.metadata.userId,
				status: FileStatus.Pending,
				isPublic: false,
			})

			// TODO: Upload `body.data` (base64) to your object storage here
			// Example: await uploadToStorage(file.id, body.data, body.mimeType)
			// Then update the file record with the storage URL:
			// await context.appDAOs.fileDao.update(file.id, { status: FileStatus.Active, fileLink: url })

			context.logger.info('File record created', { fileId: file.id })
			return Result.ok('File uploaded', { fileId: file.id })
		} catch (error) {
			context.logger.error('File upload failed', { error })
			return Result.internalError('File upload failed')
		}
	}
}
```

---

## NOTIFICATIONS

### `src/use-cases/notifications/routes.ts`
```typescript
import { RouteRegisterer } from '../../core/RouteRegisterer'
import { ListNotificationsSchema } from './list/schema'
import { ListNotificationsUseCase } from './list/use-case'
import { ProcessScheduledNotificationsSchema } from './process-scheduled/schema'
import { ProcessScheduledNotificationsUseCase } from './process-scheduled/use-case'
import { ReadNotificationSchema } from './read/schema'
import { ReadNotificationUseCase } from './read/use-case'
import { ReadAllNotificationsSchema } from './read-all/schema'
import { ReadAllNotificationsUseCase } from './read-all/use-case'
import { SendPushNotificationSchema } from './send-push-notification/schema'
import { SendPushNotificationUseCase } from './send-push-notification/use-case'
import { UnreadCountSchema } from './unread-count/schema'
import { UnreadCountUseCase } from './unread-count/use-case'

const registerer = new RouteRegisterer({ tag: 'Notifications' })

registerer.register('/list', { openapi: { summary: 'List notifications' }, useCase: ListNotificationsUseCase, requestSchema: ListNotificationsSchema })
registerer.register('/read', { openapi: { summary: 'Mark notification as read' }, useCase: ReadNotificationUseCase, requestSchema: ReadNotificationSchema })
registerer.register('/read-all', { openapi: { summary: 'Mark all as read' }, useCase: ReadAllNotificationsUseCase, requestSchema: ReadAllNotificationsSchema })
registerer.register('/unread-count', { openapi: { summary: 'Get unread count' }, useCase: UnreadCountUseCase, requestSchema: UnreadCountSchema })
registerer.register('/send-push-notification', { openapi: { summary: 'Send push notification' }, useCase: SendPushNotificationUseCase, requestSchema: SendPushNotificationSchema })
registerer.register('/process-scheduled', { openapi: { summary: 'Process scheduled notifications', hide: true }, useCase: ProcessScheduledNotificationsUseCase, requestSchema: ProcessScheduledNotificationsSchema })

export const notificationsRouter = registerer.router()
```

### `src/use-cases/notifications/list/schema.ts`
```typescript
import { z } from 'zod'
import { notificationSchema } from '../../../db/data-models/notifications'

export const ListNotificationsSchema = z.object({
	limit: z.coerce.number().int().min(1).max(100).default(20),
	offset: z.coerce.number().int().min(0).default(0),
})
export const ListNotificationsResponseSchema = z.object({ notifications: z.array(notificationSchema) })
export type ListNotificationsRequest = z.infer<typeof ListNotificationsSchema>
export type ListNotificationsResponse = z.infer<typeof ListNotificationsResponseSchema>
```

### `src/use-cases/notifications/list/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { ListNotificationsRequest, ListNotificationsResponse } from './schema'

export class ListNotificationsUseCase extends UseCase<ListNotificationsRequest, ListNotificationsResponse> {
	async execute(context: RequestContext): Promise<Result<ListNotificationsResponse>> {
		if (!context.isAuthenticated) return Result.unauthenticated<ListNotificationsResponse>('Not authenticated')
		const notifications = await context.appDAOs.notificationsDao.findByUserId(context.metadata.userId!, this.request.limit, this.request.offset)
		return Result.ok('Notifications retrieved', { notifications })
	}
}
```

### `src/use-cases/notifications/read/schema.ts`
```typescript
import { z } from 'zod'

export const ReadNotificationSchema = z.object({ notificationId: z.string() })
export const ReadNotificationResponseSchema = z.object({ success: z.boolean() })
export type ReadNotificationRequest = z.infer<typeof ReadNotificationSchema>
export type ReadNotificationResponse = z.infer<typeof ReadNotificationResponseSchema>
```

### `src/use-cases/notifications/read/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { ReadNotificationRequest, ReadNotificationResponse } from './schema'

export class ReadNotificationUseCase extends UseCase<ReadNotificationRequest, ReadNotificationResponse> {
	async execute(context: RequestContext): Promise<Result<ReadNotificationResponse>> {
		if (!context.isAuthenticated) return Result.unauthenticated<ReadNotificationResponse>('Not authenticated')
		const success = await context.appDAOs.notificationsDao.markRead(this.request.notificationId)
		return Result.ok('Notification marked as read', { success })
	}
}
```

### `src/use-cases/notifications/read-all/schema.ts`
```typescript
import { z } from 'zod'

export const ReadAllNotificationsSchema = z.object({})
export const ReadAllNotificationsResponseSchema = z.object({ count: z.number() })
export type ReadAllNotificationsRequest = z.infer<typeof ReadAllNotificationsSchema>
export type ReadAllNotificationsResponse = z.infer<typeof ReadAllNotificationsResponseSchema>
```

### `src/use-cases/notifications/read-all/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { ReadAllNotificationsRequest, ReadAllNotificationsResponse } from './schema'

export class ReadAllNotificationsUseCase extends UseCase<ReadAllNotificationsRequest, ReadAllNotificationsResponse> {
	async execute(context: RequestContext): Promise<Result<ReadAllNotificationsResponse>> {
		if (!context.isAuthenticated) return Result.unauthenticated<ReadAllNotificationsResponse>('Not authenticated')
		const count = await context.appDAOs.notificationsDao.markAllRead(context.metadata.userId!)
		return Result.ok('All notifications marked as read', { count })
	}
}
```

### `src/use-cases/notifications/unread-count/schema.ts`
```typescript
import { z } from 'zod'

export const UnreadCountSchema = z.object({})
export const UnreadCountResponseSchema = z.object({ count: z.number() })
export type UnreadCountRequest = z.infer<typeof UnreadCountSchema>
export type UnreadCountResponse = z.infer<typeof UnreadCountResponseSchema>
```

### `src/use-cases/notifications/unread-count/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { UnreadCountRequest, UnreadCountResponse } from './schema'

export class UnreadCountUseCase extends UseCase<UnreadCountRequest, UnreadCountResponse> {
	async execute(context: RequestContext): Promise<Result<UnreadCountResponse>> {
		if (!context.isAuthenticated) return Result.unauthenticated<UnreadCountResponse>('Not authenticated')
		const count = await context.appDAOs.notificationsDao.countUnread(context.metadata.userId!)
		return Result.ok('Unread count retrieved', { count })
	}
}
```

### `src/use-cases/notifications/send-push-notification/schema.ts`
```typescript
import { z } from 'zod'

export const SendPushNotificationSchema = z.object({
	recipientUserIds: z.array(z.string()).min(1),
	notificationType: z.string(),
	title: z.string(),
	body: z.string(),
	imageUrl: z.string().url().optional(),
	data: z.record(z.string(), z.unknown()).optional(),
	delayMs: z.number().int().optional(),
})
export const SendPushNotificationResponseSchema = z.object({ jobId: z.string() })
export type SendPushNotificationRequest = z.infer<typeof SendPushNotificationSchema>
export type SendPushNotificationResponse = z.infer<typeof SendPushNotificationResponseSchema>
```

### `src/use-cases/notifications/send-push-notification/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { NotificationChannel, NotificationPriority, NotificationStatus, NotificationType } from '../../../db/data-models/notifications'
import { enqueueSendPushNotification } from '../../../mq/queues/send-push-notification/send-push-notification-queue'
import { SendPushNotificationRequest, SendPushNotificationResponse } from './schema'

export class SendPushNotificationUseCase extends UseCase<SendPushNotificationRequest, SendPushNotificationResponse> {
	async execute(context: RequestContext): Promise<Result<SendPushNotificationResponse>> {
		if (!context.isAuthenticated) return Result.unauthenticated<SendPushNotificationResponse>('Not authenticated')

		// Create notification records for each recipient
		for (const userId of this.request.recipientUserIds) {
			await context.appDAOs.notificationsDao.create({
				userId,
				type: this.request.notificationType as NotificationType ?? NotificationType.General,
				channel: NotificationChannel.Push,
				priority: NotificationPriority.Normal,
				title: this.request.title,
				body: this.request.body,
				imageUrl: this.request.imageUrl,
				data: this.request.data ?? {},
				status: NotificationStatus.Pending,
			})
		}

		const jobId = await enqueueSendPushNotification(context, {
			triggeredByUserId: context.metadata.userId!,
			recipientUserIds: this.request.recipientUserIds,
			notificationType: this.request.notificationType,
			title: this.request.title,
			body: this.request.body,
			imageUrl: this.request.imageUrl,
			data: this.request.data,
		}, { delayMs: this.request.delayMs })

		return Result.ok('Push notification queued', { jobId })
	}
}
```

### `src/use-cases/notifications/process-scheduled/schema.ts`
```typescript
import { z } from 'zod'

export const ProcessScheduledNotificationsSchema = z.object({
	triggeredAt: z.number().optional().default(() => Date.now()),
})
export const ProcessScheduledNotificationsResponseSchema = z.object({ processed: z.number() })
export type ProcessScheduledNotificationsRequest = z.infer<typeof ProcessScheduledNotificationsSchema>
export type ProcessScheduledNotificationsResponse = z.infer<typeof ProcessScheduledNotificationsResponseSchema>
```

### `src/use-cases/notifications/process-scheduled/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { ProcessScheduledNotificationsRequest, ProcessScheduledNotificationsResponse } from './schema'

export class ProcessScheduledNotificationsUseCase extends UseCase<ProcessScheduledNotificationsRequest, ProcessScheduledNotificationsResponse> {
	async execute(context: RequestContext): Promise<Result<ProcessScheduledNotificationsResponse>> {
		// Find pending notifications scheduled before now
		const pending = await context.appDAOs.notificationsDao.findScheduledBefore(this.request.triggeredAt)

		context.logger.info('Processing scheduled notifications', { count: pending.length, triggeredAt: this.request.triggeredAt })

		// TODO: Process each notification — send FCM, update status, etc.
		// This is where you add your scheduling logic.

		return Result.ok('Scheduled notifications processed', { processed: pending.length })
	}
}
```

---

## PUSH TOKENS

### `src/use-cases/push-tokens/routes.ts`
```typescript
import { RouteRegisterer } from '../../core/RouteRegisterer'
import { RegisterPushTokenSchema } from './register/schema'
import { RegisterPushTokenUseCase } from './register/use-case'
import { UnregisterPushTokenSchema } from './unregister/schema'
import { UnregisterPushTokenUseCase } from './unregister/use-case'

const registerer = new RouteRegisterer({ tag: 'PushTokens' })

registerer.register('/register', { openapi: { summary: 'Register push token' }, useCase: RegisterPushTokenUseCase, requestSchema: RegisterPushTokenSchema })
registerer.register('/unregister', { openapi: { summary: 'Unregister push token' }, useCase: UnregisterPushTokenUseCase, requestSchema: UnregisterPushTokenSchema })

export const pushTokensRouter = registerer.router()
```

### `src/use-cases/push-tokens/register/schema.ts`
```typescript
import { z } from 'zod'
import { DevicePlatform, pushTokenSchema } from '../../../db/data-models/push-tokens'

export const RegisterPushTokenSchema = z.object({
	token: z.string(),
	platform: z.nativeEnum(DevicePlatform),
	deviceId: z.string(),
	appVersion: z.string().optional(),
})
export const RegisterPushTokenResponseSchema = z.object({ pushToken: pushTokenSchema })
export type RegisterPushTokenRequest = z.infer<typeof RegisterPushTokenSchema>
export type RegisterPushTokenResponse = z.infer<typeof RegisterPushTokenResponseSchema>
```

### `src/use-cases/push-tokens/register/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { RegisterPushTokenRequest, RegisterPushTokenResponse } from './schema'

export class RegisterPushTokenUseCase extends UseCase<RegisterPushTokenRequest, RegisterPushTokenResponse> {
	async execute(context: RequestContext): Promise<Result<RegisterPushTokenResponse>> {
		if (!context.isAuthenticated) return Result.unauthenticated<RegisterPushTokenResponse>('Not authenticated')
		const pushToken = await context.appDAOs.pushTokensDao.upsert({
			userId: context.metadata.userId!,
			token: this.request.token,
			platform: this.request.platform,
			deviceId: this.request.deviceId,
			appVersion: this.request.appVersion,
			lastActiveAt: Date.now(),
		})
		return Result.ok('Push token registered', { pushToken })
	}
}
```

### `src/use-cases/push-tokens/unregister/schema.ts`
```typescript
import { z } from 'zod'

export const UnregisterPushTokenSchema = z.object({ token: z.string() })
export const UnregisterPushTokenResponseSchema = z.object({ success: z.boolean() })
export type UnregisterPushTokenRequest = z.infer<typeof UnregisterPushTokenSchema>
export type UnregisterPushTokenResponse = z.infer<typeof UnregisterPushTokenResponseSchema>
```

### `src/use-cases/push-tokens/unregister/use-case.ts`
```typescript
import { RequestContext } from '../../../core/RequestContext'
import { Result } from '../../../core/Result'
import { UseCase } from '../../../core/UseCase'
import { UnregisterPushTokenRequest, UnregisterPushTokenResponse } from './schema'

export class UnregisterPushTokenUseCase extends UseCase<UnregisterPushTokenRequest, UnregisterPushTokenResponse> {
	async execute(context: RequestContext): Promise<Result<UnregisterPushTokenResponse>> {
		if (!context.isAuthenticated) return Result.unauthenticated<UnregisterPushTokenResponse>('Not authenticated')
		const success = await context.appDAOs.pushTokensDao.deleteByToken(this.request.token)
		return Result.ok('Push token unregistered', { success })
	}
}
```

---

## Adding new use cases

Follow this pattern for every new feature:

1. Create `src/use-cases/<feature>/<action>/schema.ts` with Zod request/response schemas
2. Create `src/use-cases/<feature>/<action>/use-case.ts` extending `UseCase<TRequest, TResponse>`
3. Register in `src/use-cases/<feature>/routes.ts` via `RouteRegisterer`
4. Mount router in `src/use-cases/router-v1.ts`

Always check `context.isAuthenticated` first for protected routes.
Always return `Result.ok(message, data)` or `Result.someError(message)` — never throw.
