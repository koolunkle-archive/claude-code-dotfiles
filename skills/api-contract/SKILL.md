---
name: api-contract
description: Keeps a backend API (Spring Boot or Express) and its clients (Android Retrofit/Ktor, Flutter http/dio, React fetch/axios) in sync when an endpoint, request or response DTO, field, status code or error format changes, and keeps the change safe for app versions already installed. Use when the user adds, renames, removes or changes an API endpoint or DTO, or when a client breaks because the server response changed.
---

# Changing an API contract

## 1. State the change

Before editing, write down exactly what changes: method + path, request fields, response fields (name, type, nullability), status codes and the error body format. Read the controller (`@RestController`, Express router), the DTOs, and any `@JsonProperty`, Jackson naming strategy or validation annotations (`@NotNull`, `@Valid`) that change the JSON on the wire.

## 2. Find every client

Clients often live in other repositories. Ask the user where the Android and web projects are if they are not in this one, then search for the path and the DTO field names:

- Android: Retrofit annotations (`@GET("users/{id}")`), Ktor calls, `@SerializedName` / `@Json(name=)` / `@SerialName`, the Kotlin data classes.
- Flutter: `http`/`dio` calls, `retrofit` annotations, `fromJson`/`toJson` and `@JsonKey(name:)` in models (regenerate with `dart run build_runner build --delete-conflicting-outputs` after editing `json_serializable` or `freezed` models).
- React / Node.js: `fetch(`, `axios.`, API client modules, TypeScript types for the response.
- An OpenAPI spec (`springdoc`, `openapi.yaml`), Postman collection or API docs, if present.

List what you found before editing so nothing is missed.

## 3. Stay compatible with installed apps

Released Android apps keep calling the old contract until users update, and the web may be deployed at a different time than the server.

- **Additive changes are safe**: new optional fields, new endpoints.
- **Breaking changes** (removing or renaming a field, changing a type, making an optional field required, changing a path) need a transition: keep the old field or endpoint alongside the new one, or add a versioned path (`/v2/...`), until the user confirms the oldest supported app version no longer uses it. Ask before shipping a breaking change.
- Kotlin clients: Gson ignores Kotlin nullability and puts `null` into non-null fields, crashing later; kotlinx.serialization and Moshi fail on missing fields without defaults. New response fields in Kotlin models should be nullable or have a default.
- Dart clients: a missing or `null` field in a non-nullable model field throws `type 'Null' is not a subtype of type 'String'` at parse time. New response fields should be nullable (`String?`) or have a default (`@Default` / `@JsonKey(defaultValue:)`).
- `FAIL_ON_UNKNOWN_PROPERTIES` is off in Spring Boot by default, so older servers ignore new request fields from newer clients; confirm it is not turned on in the project's Jackson config.

## 4. Update and verify

Update the server, every client model and call site, and the spec/docs in the same task. Then verify each side: server tests (`@WebMvcTest` / MockMvc or supertest) assert the actual JSON shape, and each client builds (`./gradlew assembleDebug`, `flutter analyze`, `npm run build`/`tsc`). Report any client you could not reach or verify.
