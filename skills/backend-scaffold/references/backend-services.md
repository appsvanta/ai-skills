# Backend Services, Config, Clients, Middleware, Utils

## `src/config/config.ts`
```typescript
import dotenv from 'dotenv'

dotenv.config({ path: './env/.env.dev', encoding: 'utf-8', quiet: true })

export const config = {
	server: {
		baseUrl: process.env.BASE_URL || 'http://localhost:{{PORT}}',
		port: Number.parseInt(process.env.PORT || '{{PORT}}'),
	},

	db: {
		connectionString: process.env.PG_DATABASE_URL as string,
	},

	redis: {
		host: process.env.REDIS_HOST!,
		port: Number.parseInt(process.env.REDIS_PORT || '6379'),
		password: process.env.REDIS_PASSWORD!,
	},

	bullMq: {
		connection: {
			host: process.env.REDIS_HOST!,
			port: Number.parseInt(process.env.REDIS_PORT || '6379'),
			password: process.env.REDIS_PASSWORD!,
			db: 1,
		},
	},

	jwt: {
		secret: process.env.JWT_BUSINESS_TOKEN_SECRET || 'your-secret-key-change-in-production',
	},

	email: {
		apiKey: process.env.RESEND_EMAIL_API_KEY!,
		sendMails: process.env.SEND_MAILS === 'true',
		senderEmail: process.env.EMAIL_SENDER || 'no-reply@example.com',
	},

	storage: {
		endpoint: process.env.STORAGE_ENDPOINT,
		accessKeyId: process.env.STORAGE_ACCESS_KEY_ID,
		secretAccessKey: process.env.STORAGE_SECRET_ACCESS_KEY,
		bucketName: process.env.STORAGE_BUCKET_NAME || '{{PROJECT_NAME}}',
		region: process.env.STORAGE_REGION || 'auto',
	},

	firebase: {
		projectId: process.env.FIREBASE_PROJECT_ID,
		clientEmail: process.env.FIREBASE_CLIENT_EMAIL,
		privateKey: process.env.FIREBASE_PRIVATE_KEY?.replace(/\\n/g, '\n'),
		storageBucket: process.env.FIREBASE_STORAGE_BUCKET,
	},

	mcp: {
		exampleServerPath: '/mcp/example-server',
	},
}
```

## `src/clients/redis-client.ts`
```typescript
import Redis from 'ioredis'
import { config } from '../config/config'

export const redisClient = new Redis({
	host: config.redis.host,
	port: config.redis.port,
	password: config.redis.password,
	lazyConnect: true,
})
```

## `src/clients/email-client.ts`
```typescript
import { Resend } from 'resend'
import { config } from '../config/config'

export const emailClient = new Resend(config.email.apiKey)
```

## `src/services/SessionManager.ts`
```typescript
import Redis from 'ioredis'
import { ulid } from 'ulid'

export interface SessionData {
	userId: string
	createdAt: number
}

export class SessionManager {
	private readonly PREFIX = 'session:'
	private readonly TTL_SECONDS = 60 * 60 * 24 * 30 // 30 days

	constructor(private redis: Redis) {}

	async createSession(data: { userId: string }): Promise<{ sessionId: string }> {
		const sessionId = ulid()
		const sessionData: SessionData = { userId: data.userId, createdAt: Date.now() }
		await this.redis.setex(`${this.PREFIX}${sessionId}`, this.TTL_SECONDS, JSON.stringify(sessionData))
		return { sessionId }
	}

	async getSession(sessionId: string): Promise<SessionData | null> {
		const raw = await this.redis.get(`${this.PREFIX}${sessionId}`)
		if (!raw) return null
		try { return JSON.parse(raw) } catch { return null }
	}

	async deleteSession(sessionId: string): Promise<void> {
		await this.redis.del(`${this.PREFIX}${sessionId}`)
	}

	async refreshSession(sessionId: string): Promise<boolean> {
		const result = await this.redis.expire(`${this.PREFIX}${sessionId}`, this.TTL_SECONDS)
		return result === 1
	}
}
```

## `src/services/TokenManager.ts`
```typescript
import Redis from 'ioredis'
import { ulid } from 'ulid'

export class TokenManager {
	private readonly PREFIX = 'token:'
	private readonly DEFAULT_TTL = 60 * 10 // 10 minutes

	constructor(private redis: Redis) {}

	async createVerificationCode(key: string, ttlSeconds = this.DEFAULT_TTL): Promise<string> {
		const code = Math.floor(100000 + Math.random() * 900000).toString()
		await this.redis.setex(`${this.PREFIX}${key}`, ttlSeconds, code)
		return code
	}

	async verifyCode(key: string, code: string): Promise<boolean> {
		const stored = await this.redis.get(`${this.PREFIX}${key}`)
		if (!stored) return false
		if (stored !== code) return false
		await this.redis.del(`${this.PREFIX}${key}`)
		return true
	}

	async getCode(key: string): Promise<string | null> {
		return this.redis.get(`${this.PREFIX}${key}`)
	}
}
```

## `src/services/EmailService.ts`
```typescript
import { Resend } from 'resend'
import { config } from '../config/config'
import { logger } from '../logger'

export class EmailService {
	constructor(private client: Resend) {}

	async sendEmail(args: {
		to: string | string[]
		subject: string
		html: string
		from?: string
	}): Promise<{ id: string } | null> {
		if (!config.email.sendMails) {
			logger.info('Email sending disabled (SEND_MAILS=false)', { to: args.to, subject: args.subject })
			return null
		}

		try {
			const result = await this.client.emails.send({
				from: args.from ?? config.email.senderEmail,
				to: args.to,
				subject: args.subject,
				html: args.html,
			})
			logger.info('Email sent', { to: args.to, subject: args.subject, id: result.data?.id })
			return result.data ?? null
		} catch (error) {
			logger.error('Failed to send email', { to: args.to, subject: args.subject, error })
			throw error
		}
	}

	async sendVerificationCode(email: string, code: string, appName = '{{PROJECT_NAME}}'): Promise<void> {
		await this.sendEmail({
			to: email,
			subject: `Your ${appName} verification code: ${code}`,
			html: `
				<div style="font-family: sans-serif; max-width: 480px; margin: 0 auto;">
					<h2>Your verification code</h2>
					<p>Use this code to sign in to ${appName}:</p>
					<div style="font-size: 32px; font-weight: bold; letter-spacing: 8px; margin: 24px 0; color: #333;">${code}</div>
					<p style="color: #666; font-size: 14px;">This code expires in 10 minutes. If you didn't request this, please ignore this email.</p>
				</div>
			`,
		})
	}
}
```

## `src/services/KeyValueService.ts`
```typescript
import { KeyValueDao } from '../db/dao/KeyValueDao'

export class KeyValueService {
	constructor(private dao: KeyValueDao) {}

	async get<T = any>(key: string): Promise<T | null> {
		return this.dao.get(key)
	}

	async set(key: string, value: any, lookupKeys?: string[]): Promise<void> {
		return this.dao.set(key, value, lookupKeys)
	}

	async delete(key: string): Promise<boolean> {
		return this.dao.delete(key)
	}
}
```

## `src/services/service-factory.ts`
```typescript
import type Redis from 'ioredis'
import { emailClient } from '../clients/email-client'
import type { KeyValueDao } from '../db/dao/KeyValueDao'
import { ChildLogger } from '../logger'
import { EmailService } from './EmailService'
import { KeyValueService } from './KeyValueService'
import { SessionManager } from './SessionManager'
import { TokenManager } from './TokenManager'

export interface AppServices {
	readonly sessionManager: SessionManager
	readonly tokenManager: TokenManager
	readonly emailService: EmailService
	readonly keyValueService: KeyValueService
}

export function createServices(args: {
	logger: ChildLogger
	keyValueDao: KeyValueDao
	sessionManager: SessionManager
	tokenManager: TokenManager
	redisClient: Redis
}): AppServices {
	return {
		sessionManager: args.sessionManager,
		tokenManager: args.tokenManager,
		emailService: new EmailService(emailClient),
		keyValueService: new KeyValueService(args.keyValueDao),
	}
}
```

## `src/middlewares/create-request-context.ts`
```typescript
import { Context } from 'hono'
import { createMiddleware } from 'hono/factory'
import Redis from 'ioredis'
import { ulid } from 'ulid'
import { HttpInfo } from '../core/RequestContext'
import { DB } from '../db/db'
import { createRequestContext } from '../helpers/request-context-helper'

function getSessionId(c: Context): string | undefined {
	const authHeader = c.req.header('Authorization')
	if (authHeader?.startsWith('Bearer ')) {
		return authHeader.substring(7)
	}
	return c.req.query('token') // Fallback for SSE/EventSource
}

function getHttpInfo(c: Context): HttpInfo {
	const url = new URL(c.req.url)
	const lastIndex = url.hostname.lastIndexOf('.')
	const subdomain = lastIndex > -1 ? url.hostname.substring(0, lastIndex) : ''
	return { method: c.req.method, path: c.req.path, origin: url.origin, subdomain }
}

export const createRequestContextMiddleware = (args: { db: DB; redisClient: Redis }) =>
	createMiddleware(async (c, next) => {
		const sessionId = getSessionId(c)
		const requestContext = await createRequestContext({
			type: 'http',
			sessionId,
			httpInfo: getHttpInfo(c),
			requestId: c.req.query('requestId') ?? ulid(),
			db: args.db,
			redisClient: args.redisClient,
		})
		c.set('requestContext', requestContext)
		await next()
	})
```

## `src/helpers/request-context-helper.ts`
```typescript
import { Redis } from 'ioredis'
import { ulid } from 'ulid'
import { Logger } from 'winston'
import { HttpInfo, RequestContext, RequestMetadata } from '../core/RequestContext'
import { getTracer } from '../core/Tracer'
import { createDao } from '../db/dao-factory'
import { DB } from '../db/db'
import { logger } from '../logger'
import { SessionManager } from '../services/SessionManager'
import { TokenManager } from '../services/TokenManager'
import { createServices } from '../services/service-factory'

function createContextualLogger(args: { type: string; requestId: string; originRequestId?: string }): Logger {
	return logger.child({ type: args.type, requestId: args.requestId, ...(args.originRequestId && { originRequestId: args.originRequestId }) })
}

async function initComponents(args: { db: DB; logger: Logger; redisClient: Redis }) {
	const sessionManager = new SessionManager(args.redisClient)
	const tokenManager = new TokenManager(args.redisClient)
	const appDAOs = await createDao(args.db)
	const appServices = createServices({
		logger: args.logger,
		keyValueDao: appDAOs.keyValueDao,
		sessionManager,
		tokenManager,
		redisClient: args.redisClient,
	})
	return { appDAOs, appServices }
}

export async function createRequestContext(args: {
	type: 'http' | 'pubsub' | 'worker-queue' | 'rpc'
	sessionId?: string
	httpInfo?: HttpInfo
	requestId?: string
	db: DB
	redisClient: Redis
}): Promise<RequestContext> {
	const requestId = args.requestId ?? ulid()
	const childLogger = createContextualLogger({ type: args.type, requestId })

	childLogger.info('Creating request context')

	const { appDAOs, appServices } = await initComponents({ db: args.db, logger: childLogger, redisClient: args.redisClient })

	let userId: string | undefined
	if (args.sessionId) {
		const sessionData = await appServices.sessionManager.getSession(args.sessionId)
		if (sessionData) userId = sessionData.userId
		else childLogger.warn('Invalid or expired session', { sessionId: args.sessionId })
	}

	const metadata: RequestMetadata = { sessionId: args.sessionId, userId }
	const traceHeaders = getTracer().captureTraceContext()

	return new RequestContext({ type: args.type, requestId, appDAOs, appServices, logger: childLogger, httpInfo: args.httpInfo, metadata, traceHeaders })
}

export async function createRequestContextForWorker(args: {
	userId: string
	originRequestId?: string
	db: DB
	redisClient: Redis
}): Promise<RequestContext> {
	const type = 'worker-queue'
	const requestId = ulid()
	const childLogger = createContextualLogger({ type, requestId, originRequestId: args.originRequestId })

	childLogger.info('Creating worker request context')

	const { appDAOs, appServices } = await initComponents({ db: args.db, logger: childLogger, redisClient: args.redisClient })

	const metadata: RequestMetadata = { userId: args.userId }
	const traceHeaders = getTracer().captureTraceContext()

	return new RequestContext({ type, requestId, appDAOs, appServices, logger: childLogger, metadata, traceHeaders })
}
```

## `src/helpers/TokenHelper.ts`
```typescript
import { RequestContext } from '../core/RequestContext'
import { TokenType } from '../db/data-models/token'
import { ulid } from 'ulid'

export class TokenHelper {
	static async createLoginCode(context: RequestContext, email: string): Promise<string> {
		const code = await context.appServices.tokenManager.createVerificationCode(`login:${email}`)
		return code
	}

	static async verifyLoginCode(context: RequestContext, email: string, code: string): Promise<boolean> {
		return context.appServices.tokenManager.verifyCode(`login:${email}`, code)
	}
}
```

## `src/helpers/FileHelper.ts`
```typescript
import { RequestContext } from '../core/RequestContext'
import { FileStatus, NewFile } from '../db/data-models/files'
import { ulid } from 'ulid'

export class FileHelper {
	/**
	 * Create a file record in the database.
	 * The actual file upload to object storage should be done separately.
	 */
	static async createFileRecord(context: RequestContext, args: {
		sourceType: string
		bucket: string
		name?: string
		ext?: string
		createdBy?: string
	}) {
		return context.appDAOs.fileDao.create({
			sourceType: args.sourceType,
			bucket: args.bucket,
			name: args.name,
			ext: args.ext,
			createdBy: args.createdBy,
			status: FileStatus.Pending,
			isPublic: false,
		})
	}
}
```

## `src/utils/string-utils.ts`
```typescript
// Add your string utility functions here
```

## `src/utils/jwt-utils.ts`
```typescript
import { sign, verify } from 'hono/jwt'
import { config } from '../config/config'

export async function createUserJwt(userId: string): Promise<string> {
	const nowInSeconds = Math.floor(Date.now() / 1000)
	return sign({ userId, nbf: nowInSeconds, iat: nowInSeconds }, config.jwt.secret)
}

export async function decodeUserJwt(token: string): Promise<{ userId: string } | null> {
	try {
		const decoded = await verify(token, config.jwt.secret)
		return { userId: decoded.userId as string }
	} catch {
		return null
	}
}
```


## `src/utils/zod-utils.ts`
```typescript
import { z } from 'zod'

//
export const BooleanStringSchema = z
	.enum(['true', 'false'])
	.transform<boolean>((value) => value === 'true')

//
export const MonthStringSchema = z
	.string()
	.regex(/^\d{4}-\d{2}$/, 'Invalid month format, expected YYYY-MM')

//
export const EmptySchema = z.object({})

//
export const DatetimeSchema = z
	.union([
		z.string().refine((val) => !isNaN(Date.parse(val)), {
			message: 'Invalid ISO date string',
		}),
		z.number().refine((val) => val > 0, { message: 'Invalid epoch time' }),
		z.date(),
	])
	.transform((val) => {
		if (typeof val === 'string') {
			return new Date(val).getTime()
		}
		if (typeof val === 'number') {
			return val // assume it's already in ms
		}
		if (val instanceof Date) {
			return val.getTime()
		}
		throw new Error('Invalid date input')
	})

/**
 * Validates and formats a phone number
 */
export const PhoneNumberSchema = z
	.string('Invalid phone number')
	.overwrite((val) => {
		if (val === '') return ''
		let cleaned = val.replace(/[^\d+]/g, '')
		// Ensure the value always starts with +
		if (cleaned && !cleaned.startsWith('+')) {
			cleaned = '+' + cleaned
		}
		return cleaned
	})
	.refine((val) => val === '' || (val.length >= 8 && val.length <= 15), {
		message: 'Invalid phone number',
	})
```

## `src/utils/currency-utils.ts`
```typescript
/**
 * Formats a numeric amount with the given currency code.
 *
 * @param amount   - The numeric value to format.
 * @param currency - The currency code (e.g. "USD", "EUR").
 * @param decimals - Number of decimal places (default 2).
 * @returns Formatted string, e.g. "USD 42.99" or "EUR 150".
 */
export function formatCurrency(
	amount: number,
	currency: string,
	decimals = 2,
): string {
	return `${currency} ${amount.toFixed(decimals)}`
}
```

## `src/utils/date-utils.ts`
```typescript
import {
	endOfDay,
	endOfMonth,
	format,
	getDay,
	getDaysInMonth,
	parse,
	startOfDay,
	startOfWeek,
	subMonths,
} from 'date-fns'
import { fromZonedTime, toZonedTime } from 'date-fns-tz'

export const dtfDateTime = 'MMMM dd, yyyy, hh:mm a'
export const dtfTime = 'hh:mm a'

export type DayOfWeek =
	| 'sunday'
	| 'monday'
	| 'tuesday'
	| 'wednesday'
	| 'thursday'
	| 'friday'
	| 'saturday'

export function getDayOfWeek(date: Date): DayOfWeek {
	const days = [
		'sunday',
		'monday',
		'tuesday',
		'wednesday',
		'thursday',
		'friday',
		'saturday',
	] as const
	return days[getDay(date)]
}

export function getMonthName(date: Date): string {
	return format(date, 'MMMM')
}

export function getLastDayOfMonth(date: Date): number {
	return getDaysInMonth(date)
}

export function getDaysRemainingInMonth(date: Date): number {
	return getDaysInMonth(date) - date.getDate()
}

export function getTimeString(date: Date): string {
	return date.toTimeString().slice(0, 5) // HH:MM format
}

export function getMonthString(date: Date | number | string): string {
	return format(parseToDate(date), 'yyyy-MM')
}

export function getDateString(date: Date): string {
	return format(date, 'yyyy-MM-dd')
}

export function parseTimeToDate(date: Date, hhmm: string): Date {
	const baseDate = startOfDay(date)
	const parsedTime = parse(hhmm, 'HH:mm', baseDate)
	return parsedTime
}

export function formatTimeForVoice(time: string): string {
	const [hours, minutes] = time.split(':')
	const hour = parseInt(hours)
	const min = parseInt(minutes)

	if (hour === 0) {
		return min === 0 ? '12 midnight' : `12:${minutes.padStart(2, '0')} AM`
	} else if (hour < 12) {
		return min === 0 ? `${hour} AM` : `${hour}:${minutes.padStart(2, '0')} AM`
	} else if (hour === 12) {
		return min === 0 ? '12 noon' : `12:${minutes.padStart(2, '0')} PM`
	} else {
		const displayHour = hour - 12
		return min === 0
			? `${displayHour} PM`
			: `${displayHour}:${minutes.padStart(2, '0')} PM`
	}
}

export function getDateStringInTimezone(date: Date | number, timezone: string): string {
	return format(toZonedTime(new Date(date), timezone), 'yyyy-MM-dd')
}

export function getDayOfMonthInTimezone(date: Date | number, timezone: string): number {
	return toZonedTime(new Date(date), timezone).getDate()
}

export function getDayOfWeekInTimezone(date: Date | number, timezone: string): DayOfWeek {
	return getDayOfWeek(toZonedTime(new Date(date), timezone))
}

export const zoned = {
	formatDateForDisplay: (date: Date | number | string, timezone: string): string => {
		return format(toZonedTime(parseToDate(date), timezone), 'EEE, MMM d')
	},

	formatTimeRangeForDisplay: (
		startTime: Date | number | string,
		endTime: Date | number | string,
		timezone: string,
	) => {
		const startZoned = toZonedTime(parseToDate(startTime), timezone)
		const endZoned = toZonedTime(parseToDate(endTime), timezone)
		const startDateStr = format(startZoned, 'EEE, MMM d')
		const startTimeStr = formatTimeForDisplay(startZoned)
		const endTimeStr = formatTimeForDisplay(endZoned)
		return `${startDateStr} • ${startTimeStr} - ${endTimeStr}`
	},

	formatDateForVoice: (datetime: Date | number, timezone: string) => {
		const zonedDate = toZonedTime(datetime, timezone)
		return format(zonedDate, 'EEEE, MMMM do')
	},
	formatDatetimeForVoice: (datetime: Date | number, timezone: string) => {
		const zonedDate = toZonedTime(datetime, timezone)
		return format(zonedDate, 'EEEE, MMMM do, h:mm a')
	},

	startOfDay: (date: Date | number, timezone: string): Date => {
		const zonedDate = toZonedTime(date, timezone)
		return startOfDay(zonedDate)
	},

	endOfDay: (date: Date | number, timezone: string): Date => {
		const zonedDate = toZonedTime(date, timezone)
		return endOfDay(zonedDate)
	},

	startAndEndOfDay: (date: Date | number | string, timezone: string): { start: Date; end: Date } => {
		const zonedDate = toZonedTime(parseToDate(date), timezone)
		return {
			start: startOfDay(zonedDate),
			end: endOfDay(zonedDate),
		}
	},

	dayRange: (date: Date, timezone: string): { from: number; to: number } => {
		const dayStart = startOfDay(date)
		const dayEnd = endOfDay(date)
		return {
			from: fromZonedTime(dayStart, timezone).getTime(),
			to: fromZonedTime(dayEnd, timezone).getTime(),
		}
	},

	monthRange: (date: Date, timezone: string): { from: number; to: number } => {
		const monthStart = new Date(date.getFullYear(), date.getMonth(), 1)
		const monthEnd = endOfMonth(date)
		return {
			from: fromZonedTime(monthStart, timezone).getTime(),
			to: fromZonedTime(monthEnd, timezone).getTime(),
		}
	},

	weekRange: (date: Date, timezone: string, weekStartsOn: 0 | 1 = 1): { from: number; to: number } => {
		const wkStart = startOfWeek(date, { weekStartsOn })
		const dayEnd = endOfDay(date)
		return {
			from: fromZonedTime(wkStart, timezone).getTime(),
			to: fromZonedTime(dayEnd, timezone).getTime(),
		}
	},
}

export const formatDatetimeForVoice = (datetime: Date): string => {
	return format(datetime, 'EEEE, MMMM do, h:mm a')
}

export function startOfDayZoned(date: Date | number, timezone: string): Date {
	const zonedDate = toZonedTime(date, timezone)
	return startOfDay(zonedDate)
}

export function formatMinutesDuration(durationMinutes: number): string {
	if (durationMinutes <= 0) return '0 minutes'

	const hours = Math.floor(durationMinutes / 60)
	const minutes = durationMinutes % 60

	if (hours === 0) {
		return minutes === 1 ? '1 minute' : `${minutes} minutes`
	}

	if (minutes === 0) {
		return hours === 1 ? '1 hour' : `${hours} hours`
	}

	const hourText = hours === 1 ? '1 hour' : `${hours} hours`
	const minuteText = minutes === 1 ? '1 minute' : `${minutes} minutes`

	return `${hourText} and ${minuteText}`
}

export function formatDateForDisplay(date: Date | number | string): string {
	return format(parseToDate(date), 'EEE, MMM d')
}

export function formatTimeForDisplay(date: Date | number | string): string {
	return format(parseToDate(date), 'hh:mm a')
}

export function formatDateTimeForDisplay(date: Date | number | string): string {
	return format(parseToDate(date), "EEE, MMM d 'at' hh:mm a")
}

export function formatDurationForDisplay(startTime: number, endTime: number): string {
	const durationMs = endTime - startTime
	const minutes = Math.round(durationMs / (1000 * 60))
	return formatMinutesDuration(minutes)
}

export function formatSimpleDateForDisplay(date: Date | number | string): string {
	return format(parseToDate(date), 'MM/dd/yyyy')
}

export function formatTimeTo12Hour(time24: string): string {
	const [hourStr, minute] = time24.split(':')
	let hours = parseInt(hourStr, 10)
	const ampm = hours >= 12 ? 'PM' : 'AM'
	hours = hours % 12
	if (hours === 0) hours = 12
	return `${hours}:${minute} ${ampm}`
}

export function formatTimeRangeForDisplay(startTime: Date | number, endTime: Date | number): string {
	const startDateStr = format(startTime, 'EEE, MMM d')
	const startTimeStr = formatTimeForDisplay(startTime)
	const endTimeStr = formatTimeForDisplay(endTime)
	return `${startDateStr} • ${startTimeStr} - ${endTimeStr}`
}

export function parseToDate(date: Date | number | string): Date {
	if (date instanceof Date) return date
	if (typeof date === 'number') return new Date(date)
	if (typeof date === 'string') {
		const asNumber = Number(date)
		if (!Number.isNaN(asNumber) && date.trim() !== '') {
			return new Date(asNumber)
		}
		return new Date(date)
	}
	throw new Error('Invalid date type')
}

interface ParseISOOptions {
	assumeUTC?: boolean
}

export function parseISOToEpoch(isoString: string, options: ParseISOOptions = { assumeUTC: false }): number {
	if (typeof isoString !== 'string' || isoString.trim() === '') {
		throw new Error('Invalid input: A non-empty string is required.')
	}
	let processedString = isoString
	const hasTimezoneInfo = /Z|[\+\-]\d{2}:\d{2}$/.test(isoString)
	if (options.assumeUTC && !hasTimezoneInfo) {
		processedString += 'Z'
	}
	const epochMilliseconds = Date.parse(processedString)
	if (isNaN(epochMilliseconds)) {
		throw new Error(`Invalid or unparsable ISO 8601 date string: "${isoString}"`)
	}
	return epochMilliseconds
}

export function getPreviousMonth(month: string): string {
	const [year, m] = month.split('-').map(Number)
	const date = new Date(year, m - 1, 1)
	return getMonthString(subMonths(date, 1))
}

export interface MonthBoundaries {
	month: string
	monthStart: Date
	monthEnd: Date
	lastMonthStart: Date
	lastMonth: string
	targetYear: number
	targetMonthIndex: number
}

export function parseMonthBoundaries(timezone: string, requestedMonth: string): MonthBoundaries {
	const [targetYear, targetMonthIndex] = requestedMonth.split('-').map(Number) as [number, number]
	const monthIndex = targetMonthIndex - 1
	const month = `${targetYear}-${String(targetMonthIndex).padStart(2, '0')}`
	const naiveMonthStart = new Date(targetYear, monthIndex, 1)
	const naiveMonthEnd = new Date(targetYear, monthIndex + 1, 1)
	const naiveLastMonthStart = new Date(targetYear, monthIndex - 1, 1)
	return {
		month,
		monthStart: fromZonedTime(naiveMonthStart, timezone),
		monthEnd: fromZonedTime(naiveMonthEnd, timezone),
		lastMonthStart: fromZonedTime(naiveLastMonthStart, timezone),
		lastMonth: getMonthString(naiveLastMonthStart),
		targetYear,
		targetMonthIndex: monthIndex,
	}
}
```

## `src/utils/error-utils.ts`
```typescript
/**
 * Extracts a human-readable message from an unknown error.
 */
export function errorMessage(error: unknown): string {
	return error instanceof Error ? error.message : 'Unknown error'
}
```

## `src/utils/diff-utils.ts`
```typescript
export interface FieldChange<T = any> {
	field: string
	oldValue: T
	newValue: T
	displayName?: string
}

export interface DiffOptions {
	excludeFields?: string[]
	fieldDisplayNames?: Record<string, string>
	customComparisons?: Record<string, (oldValue: any, newValue: any) => boolean>
}

export function getDiff<T extends Record<string, any>>(
	oldObject: T,
	newObject: Partial<T>,
	options: DiffOptions = {},
): FieldChange[] {
	const {
		excludeFields = ['id', 'createdAt', 'updatedAt'],
		fieldDisplayNames = {},
		customComparisons = {},
	} = options

	const changes: FieldChange[] = []

	for (const [key, newValue] of Object.entries(newObject)) {
		if (excludeFields.includes(key)) continue
		const oldValue = oldObject[key]
		const customComparison = customComparisons[key]
		const hasChanged = customComparison ? !customComparison(oldValue, newValue) : !isEqual(oldValue, newValue)
		if (hasChanged) {
			changes.push({ field: key, oldValue, newValue, displayName: fieldDisplayNames[key] || key })
		}
	}

	return changes
}

export function getChangedFieldNames(changes: FieldChange[]): string[] {
	return changes.map((change) => change.displayName || change.field)
}

export function getChangesSummary(changes: FieldChange[]): string {
	if (changes.length === 0) return 'No changes detected'
	const fieldNames = getChangedFieldNames(changes)
	if (fieldNames.length === 1) return fieldNames[0]
	if (fieldNames.length === 2) return fieldNames.join(' and ')
	const lastField = fieldNames[fieldNames.length - 1]
	const otherFields = fieldNames.slice(0, -1)
	return `${otherFields.join(', ')}, and ${lastField}`
}

function isEqual(a: any, b: any): boolean {
	if (a === b) return true
	if (a == null && b == null) return true
	if (a == null || b == null) return false
	if (typeof a !== typeof b) return false
	if (Array.isArray(a) && Array.isArray(b)) {
		if (a.length !== b.length) return false
		for (let i = 0; i < a.length; i++) {
			if (!isEqual(a[i], b[i])) return false
		}
		return true
	}
	if (typeof a === 'object' && typeof b === 'object') {
		const keysA = Object.keys(a)
		const keysB = Object.keys(b)
		if (keysA.length !== keysB.length) return false
		for (const key of keysA) {
			if (!keysB.includes(key) || !isEqual(a[key], b[key])) return false
		}
		return true
	}
	return false
}
```

## `src/utils/file-utils.ts`
```typescript
export interface ExtensionType {
	type: 'image' | 'video' | 'file'
	folderName: string
}

const extensionTypes: Record<string, ExtensionType> = {
	// Images
	'.jpg': { type: 'image', folderName: 'images' },
	'.jpeg': { type: 'image', folderName: 'images' },
	'.png': { type: 'image', folderName: 'images' },
	'.gif': { type: 'image', folderName: 'images' },
	'.webp': { type: 'image', folderName: 'images' },
	'.svg': { type: 'image', folderName: 'images' },
	'.heic': { type: 'image', folderName: 'images' },
	'.heif': { type: 'image', folderName: 'images' },
	// Videos
	'.mp4': { type: 'video', folderName: 'videos' },
	'.mov': { type: 'video', folderName: 'videos' },
	'.avi': { type: 'video', folderName: 'videos' },
	'.webm': { type: 'video', folderName: 'videos' },
	'.mkv': { type: 'video', folderName: 'videos' },
	// Documents
	'.pdf': { type: 'file', folderName: 'files' },
	'.doc': { type: 'file', folderName: 'files' },
	'.docx': { type: 'file', folderName: 'files' },
	'.xls': { type: 'file', folderName: 'files' },
	'.xlsx': { type: 'file', folderName: 'files' },
	'.txt': { type: 'file', folderName: 'files' },
}

export function getExtensionsType(ext: string): ExtensionType | undefined {
	const normalizedExt = ext.startsWith('.') ? ext : `.${ext}`
	return extensionTypes[normalizedExt.toLowerCase()]
}

export function isExtensionSupported(ext: string): boolean {
	return getExtensionsType(ext) !== undefined
}

export function getSupportedExtensions(type?: 'image' | 'video' | 'file'): string[] {
	if (!type) return Object.keys(extensionTypes)
	return Object.entries(extensionTypes)
		.filter(([_, info]) => info.type === type)
		.map(([ext]) => ext)
}
```

## `src/utils/text-utils.ts`
```typescript
import { Blob, Buffer } from 'buffer'
import * as fs from 'fs'
import * as os from 'os'
import * as path from 'path'
import { ulid } from 'ulid'

export function createFileStreamFromText(text: string): fs.ReadStream {
	const tmpDir = os.tmpdir()
	const tmpFile = path.join(tmpDir, `tempfile-${ulid()}-${Date.now()}.txt`)
	fs.writeFileSync(tmpFile, text, 'utf8')
	return fs.createReadStream(tmpFile)
}

export function textToUint8Array(text: string): Uint8Array {
	return new TextEncoder().encode(text)
}

export function textToBuffer(text: string): Buffer {
	return Buffer.from(text, 'utf8')
}

export function textToBlob(text: string): Blob {
	return new Blob([text], { type: 'text/plain' })
}

export function randomVerificationCode(): string {
	const a = Math.floor(Math.random() * 9) + 1
	const b = Math.floor(Math.random() * 10)
	const c = Math.floor(Math.random() * 10)
	const x = Math.floor(Math.random() * 10)
	const y = Math.floor(Math.random() * 10)
	const z = Math.floor(Math.random() * 10)

	const patterns = [
		`${a}${b}${c}${a}${y}${z}`,
		`${a}${b}${c}${x}${b}${z}`,
		`${a}${b}${c}${x}${y}${a}`,
		`${a}${a}${b}${c}${x}${y}`,
		`${a}${b}${b}${c}${x}${y}`,
		`${a}${b}${c}${c}${x}${y}`,
		`${a}${b}${c}${x}${x}${y}`,
		`${a}${b}${c}${x}${y}${y}`,
		`${a}${b}${c}${a}${b}${x}`,
		`${a}${b}${c}${x}${b}${c}`,
		`${a}${b}${c}${x}${a}${c}`,
	]
	return patterns[Math.floor(Math.random() * patterns.length)]
}
```

## `src/utils/record-utils.ts`
```typescript
export function topKeyByValue(record: Record<string, number>, fallback = 'other'): string {
	return Object.entries(record).sort(([, a], [, b]) => b - a)[0]?.[0] ?? fallback
}

export function sumBy<T>(items: T[], selector: (item: T) => number | null | undefined): number {
	let total = 0
	for (const item of items) {
		total += selector(item) ?? 0
	}
	return Math.round(total * 100) / 100
}

export function sumTotal<T extends { total?: number | null }>(items: T[]): number {
	return sumBy(items, (i) => i.total)
}

export interface TrendResult {
	percentageChange: number
	trendDirection: 'up' | 'down' | 'stable'
}

export type BudgetStatusLevel = 'exceeded' | 'nearing_limit' | 'on_track'

export interface BudgetStatus {
	amount: number
	spent: number
	percentage: number
	status: BudgetStatusLevel
}

export function computeBudgetStatus(spent: number, budgetAmount: number): BudgetStatus {
	const percentage = Math.round((spent / budgetAmount) * 10000) / 100
	return {
		amount: budgetAmount,
		spent,
		percentage,
		status: percentage > 100 ? 'exceeded' : percentage > 80 ? 'nearing_limit' : 'on_track',
	}
}

export function calculateTrend(current: number, previous: number): TrendResult {
	let percentageChange = 0
	let trendDirection: 'up' | 'down' | 'stable' = 'stable'

	if (previous > 0) {
		percentageChange = Math.round(((current - previous) / previous) * 10000) / 100
		if (percentageChange > 1) trendDirection = 'up'
		else if (percentageChange < -1) trendDirection = 'down'
	} else if (current > 0) {
		percentageChange = 100
		trendDirection = 'up'
	}

	return { percentageChange, trendDirection }
}
```

## `src/utils/instructions-utils.ts`
```typescript
import fs from 'fs'
import path from 'path'

export async function loadInstructionsString(instructionsPath: string): Promise<string> {
	const p = path.resolve(getRootDir(), instructionsPath)
	return fs.promises.readFile(p, 'utf-8')
}

export async function loadInstructionsStringAndFormat(
	instructionsPath: string,
	replacements: Record<string, string>,
): Promise<string> {
	const p = path.resolve(getRootDir(), instructionsPath)
	const instructions = await fs.promises.readFile(p, 'utf-8')
	return replaceStringValues(instructions, replacements)
}

export function replaceStringValues(input: string, replacements: Record<string, string>): string {
	let result = input
	Object.entries(replacements).forEach(([key, value]) => {
		const placeholder = `{${key}}`
		result = result.replace(new RegExp(placeholder, 'g'), value)
	})
	return result
}

function getRootDir() {
	return path.resolve(__dirname, '../../')
}
```

## `src/utils/swagger-utils.ts`
```typescript
import { swaggerUI } from '@hono/swagger-ui'
import { openAPISpecs } from 'hono-openapi'
import { Hono } from 'hono'

export function createOpenApiSpecs(app: Hono) {
	app.get('/openapi', openAPISpecs(app, {
		documentation: {
			info: { title: '{{PROJECT_NAME}} API', version: '1.0.0', description: '{{PROJECT_DESCRIPTION}}' },
			servers: [{ url: '/', description: 'Current server' }],
		},
	}))
	app.get('/doc', swaggerUI({ url: '/openapi' }))
}
```

## `src/utils/slugify.ts`
```typescript
export function slugify(str: string): string {
	return str
		.toLowerCase()
		.trim()
		.replace(/[^\w\s-]/g, '')
		.replace(/[\s_-]+/g, '-')
		.replace(/^-+|-+$/g, '')
}
```
