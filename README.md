# README #

This specification describes the REST interfaces of the **Bike Maintainer** backend – an application for
digitizing maintenance schedules for motorcycles and cars. It covers the management of vehicles, their
maintenance tasks (intervals based on km and/or months), and the maintenance history.

The module contains only the OpenAPI definition (`src/main/resources/maintenance-api.yaml`) and is bundled
as an artifact via the `maven-remote-resources-plugin`, so it can be included by consuming projects
(e.g. `maintainer-backend`). There, the server code (API interfaces and models) is generated from this
specification using the `openapi-generator-maven-plugin` (generator `spring`, `interfaceOnly`).

## Architecture Principles ##

### Naming Convention ###

+ Property names: Consistently camelCase (e.g. currentMileage, mileageAtPerformed).
+ Schemas: Named according to the pattern {Entity}Request / {Entity}Response (e.g. VehicleRequest, VehicleResponse).
+ Paths: Resources are located under `/api/v1/vehicles`; MaintenanceTasks and MaintenanceLogs are modeled as
  sub-resources of a Vehicle (`/api/v1/vehicles/{vehicleId}/maintenance-tasks`, `.../maintenance-logs`).

### Data Types & Formats ###

+ IDs: All IDs (vehicleId, taskId, logId, ...) are `integer` with `format: int64` (DB auto-increment), not UUIDs.
+ Timestamps: Creation/modification timestamps (createdAt, updatedAt) use `date-time` (ISO-8601). Plain dates
  without a time component (e.g. performedAt) use `date`.
+ Enums: Fixed value ranges are modeled as `enum` (e.g. VehicleType: MOTORCYCLE, CAR).
+ Distances: Mileage readings and intervals (currentMileage, intervalKm, mileageAtPerformed, ...) are
  `integer` and expressed in kilometers.

### Data Quality (Validation) ###

+ Required fields: Only fields that are functionally mandatory are marked as `required` (e.g. name/type for
  Vehicle, performedAt/mileageAtPerformed for MaintenanceLog); purely optional attributes (make, model,
  description, notes, ...) remain deliberately optional.
+ Constraints: `maxLength` specifications are based on the expected field lengths in the backend (e.g. name: 255,
  description/notes: 1000).

## Authentication ##

+ Session based: `login` sets a session cookie (`JSESSIONID`, HttpOnly); declared as security scheme `cookieAuth` and
  required globally. Public operations (`register`, `verify-email*`, `login`, `password-reset/*`) override this with
  `security: []`.
+ Email verification: `register` creates an unverified account and emails a link; login is possible only after
  `verify-email`.
+ No account enumeration: `register`, `verify-email/resend` and `password-reset/request` always answer the same,
  whether the email is registered or not; failed logins and account lockout are indistinguishable from wrong
  credentials / the IP rate limit.
+ Bot protection (the portal is open to the public): endpoints that send emails to an address entered by the client
  (`register`, `verify-email/resend`, `password-reset/request`) require an `altcha` field with a solved ALTCHA
  proof-of-work challenge from `GET /api/v1/auth/challenge` (protocol v2, self-hosted, no third party; one-time use,
  expires after a few minutes) – otherwise **400** with `code: CAPTCHA_INVALID`. The challenge is an opaque object
  (`AltchaChallenge`) that clients hand to the ALTCHA widget unchanged. `RegisterRequest.website` is a honeypot:
  filled in → 202 as usual, but nothing happens.
+ Daily email limit: all emails together count towards a global daily limit; when it is reached, the endpoints above
  answer **429** with `code: MAIL_QUOTA_EXCEEDED` – identically for known and unknown addresses. A 429 without code
  is the per-IP/per-account rate limit.
+ CSRF: the server sets an `XSRF-TOKEN` cookie that state-changing requests must echo in the `X-XSRF-TOKEN` header.
+ Every vehicle belongs to one user. Resources of other users are answered with **404** (not 403), so that existing
  IDs cannot be probed. Missing/expired login is **401**, missing role or CSRF token is **403**.
+ Roles: `USER` (default on registration) and `ADMIN`.
+ Language: each user has a preferred `language` (`de`/`en`), set on registration and changeable via
  `PATCH /api/v1/auth/me`; it is used for the UI, emails and the PDF report. `ErrorResponse.message` is technical
  (English) and not meant for display.

## Operating Modes ##

+ The service runs in one of two modes, reported by the public `GET /api/v1/config` (`mode`):
  + `portal` (default): public internet operation with the account-based authentication described above.
  + `household`: private operation in a trusted home network. There are no passwords; people pick a profile via
    `/api/v1/profiles/{profileId}/select`, which starts the same kind of session as a login. Profiles only separate
    the vehicles of the household members for clarity – they are not a security boundary.
+ Mode-specific endpoints answer **404** in the other mode: `Profiles` exist only in `household`; registration,
  email verification (incl. the ALTCHA `challenge`), login, password and admin endpoints exist only in `portal`. `me` and `logout` exist in both.
+ Household profiles have a `displayName` (unique, 1–50 characters) but no email, so `UserResponse.email` is
  optional. A profile can only be deleted while it has no vehicles (**409** otherwise).

## Subscription (portal mode) ##

+ Every account has an access status, returned as `UserResponse.accessStatus` (with `accessUntil` and
  `hasSubscription`) by `GET /api/v1/auth/me`:
  + `TRIAL`: free trial, starting when the email address is verified; full access, but worksheets carry a demo
    QR code without the vehicle ID, so the app does not scan them.
  + `ACTIVE`: paid subscription; full access. A failed payment keeps `ACTIVE` until the payment provider ends the
    subscription.
  + `EXPIRED`: trial or subscription ended; the account is **read-only**. Writing vehicle data (vehicles, tasks,
    logs, target values, import) and worksheet downloads answer **403** with `code: SUBSCRIPTION_REQUIRED`.
    Reading, export, the maintenance report, checklist, shim calculation, all deletions, logout and the account
    settings stay available.
  + `FULL`: household mode, and administrators in portal mode (they run the service); nothing is restricted.
+ Buying and managing (payment provider Paddle, merchant of record): `POST /api/v1/subscription/checkout` returns the
  address of the payment page of the web app with a Paddle transaction attached; that page is the only one that
  loads Paddle.js (client token from `GET /api/v1/config`, field `payment`). `POST /api/v1/subscription/customer-portal`
  returns the address of Paddle's customer portal. The client navigates there with a full page load. No payment
  data passes through this service. Both answer 404 in household mode.
+ `POST /api/v1/webhooks/paddle` receives the provider's notifications (`Paddle-Signature` header, no session,
  no CSRF); it is not meant for clients.
+ Trial length and price are configuration of the deployment and of the provider, not part of this API.

## Resources ##

+ **Config** (`/api/v1/config`) – Public configuration of the service: operating mode, website address and, in portal
  mode, the public values for the payment page.
+ **Profiles** (`/api/v1/profiles`) – List, create, rename, delete and select household profiles (household mode only).

+ **Auth** (`/api/v1/auth/...`) – `challenge` (ALTCHA), `register`, `verify-email` and `verify-email/resend`, `login`, `logout`, `me`
  (current user), `password` (change password), `password-reset/request` and `password-reset/confirm` (reset via
  emailed token).
+ **Subscription** (`/api/v1/subscription/...`) – `checkout` and `customer-portal` of the payment provider
  (portal mode only).
+ **Webhooks** (`/api/v1/webhooks/paddle`) – Notifications of the payment provider (portal mode only).
+ **Device sessions** (`/api/v1/auth/device-session`) – An app exchanges its single-use device token for a session and
  a new token. With `nextDeviceToken` it chooses the new token itself and stores it before sending, so a lost answer
  does not cost the login: it then presents the new token first, the old one only after a 401.
+ **Admin** (`/api/v1/admin/users`) – List users and change their role/active state (role `ADMIN` only).
+ **Vehicles** (`/api/v1/vehicles`) – CRUD for vehicles (motorcycle/car) including current mileage.
  `PUT .../{vehicleId}/mileage` only raises the current mileage and leaves the other fields alone, so clients can send
  it later (offline queue) without overwriting other changes; same value → 200 unchanged, lower value → 409
  `MILEAGE_BELOW_CURRENT`.
+ **MaintenanceTasks** (`/api/v1/vehicles/{vehicleId}/maintenance-tasks`) – Maintenance tasks for a vehicle with
  km- and/or month-based intervals.
+ **MaintenanceLogs** (`/api/v1/vehicles/{vehicleId}/maintenance-logs`) – History of maintenance performed
  (date, mileage, completed tasks).
  An optional `clientEntryId` (UUID, unique per vehicle) makes creating a log safe to repeat: a second create with the
  same id returns the existing log with 200 instead of creating a duplicate (offline queue of the app).
+ **Custom specifications** (`/api/v1/vehicles/{vehicleId}/custom-specifications`) – Own target values of a vehicle
  beyond the fixed ones (name, unit, lower and/or upper limit, optional task), at most 50 active per vehicle. Measured
  values go into `measurements.customMeasurements` of a log, with a status computed when read. Deleting a target value
  that has measurements archives it instead (200 instead of 204); creating one with the name of an archived one
  restores it. Left out `customMeasurements` keep the stored values, so older clients cannot delete them.
+ **VehicleTemplates** (`/api/v1/vehicle-templates`, `POST /api/v1/vehicles/{vehicleId}/template`) – Search and view
  maintenance plans from the catalog `bike-maintainer-templates` (values are guidelines without warranty) and apply
  selected tasks to a vehicle. Applying twice skips tasks the vehicle already has (`templateKey` on the task).
+ **MaintenanceReport** (`/api/v1/vehicles/{vehicleId}/maintenance-report`) – Maintenance report/history of a
  vehicle as a PDF download (`application/pdf`).

## Build ##

```bash
mvn clean package
```

Produces a jar that contains the OpenAPI specification as a resource and can be included as a Maven dependency
in other modules.
