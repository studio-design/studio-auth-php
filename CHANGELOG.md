# studio-design/studio-auth-php

## [0.12.0](https://github.com/studio-design/studio-auth/compare/sdk-v0.11.1...sdk-v0.12.0) (2026-12-17)


### ⚠ BREAKING CHANGES

* **sdk:** Organization (and MyOrganization, which includes it) gains the required member is_guest_sso_enforced. Typed fixtures and mocks that build these objects must supply it. The 422 of PATCH /admin/organizations/{organization_id} is now a plain ProblemDetails: branch on type, and read organization_name only for organization-name-already-exists.
* **sdk:** In the TS SDK, operations take path parameters, the request body and query parameters as arguments followed by an options object (`issueTokens(body, { baseUrl, auth })`), and resolve to `{ data, status, headers }` for every HTTP status; branch on `status`. The `client` export, `client.setConfig()`, `throwOnError` and the `CreateClientConfig` type are removed: pass `baseUrl` and `auth` in the options of each call. A call without `baseUrl` rejects with a TypeError, and a network failure or a malformed JSON body rejects instead of resolving. `getOpenIdConfiguration` is renamed to `getOpenIDConfiguration`, enum keys are the enum values (`AdminPortalIntent.audit_log`), per-operation types are `<operation>Response` / `<operation>Response<status>`, and an empty body is `undefined`. The PHP SDK is unchanged.

### Features

* **sdk:** add is_guest_sso_enforced to the Organization schema and the admin update ([a805c2c](https://github.com/studio-design/studio-auth/commit/a805c2ce44786d6bf05e695b4e62b72fd0a2b76f))
* **sdk:** declare 503 on the admin and organization APIs for a signing key outage ([bc96d19](https://github.com/studio-design/studio-auth/commit/bc96d1993fd915b93986c44193b1a0aa75416c02))
* **sdk:** declare 503 on the user MFA reset by ID and second factor count APIs ([229c8b2](https://github.com/studio-design/studio-auth/commit/229c8b2913400d00480e97feb64925f7bc8ec379))
* **sdk:** describe reading how many second factors a user has enrolled ([d02ab07](https://github.com/studio-design/studio-auth/commit/d02ab0710fbf8e039c91567a8ad2391092c02f85))
* **sdk:** describe resetting a user's MFA by user ID ([59071c3](https://github.com/studio-design/studio-auth/commit/59071c37169600efc079d666ab00f2ea282f7b9b))
* **sdk:** generate the Node SDK with orval ([dc33010](https://github.com/studio-design/studio-auth/commit/dc330103cb5333dd65827e996c1c722fb56b102b))
* ユーザーの第 2 要素の件数を読む管理 API を足す ([1d0872d](https://github.com/studio-design/studio-auth/commit/1d0872d37fa6400659b50b80d27a79fee864a6d8))


### Bug Fixes

* 署名鍵ストアの障害時に管理・組織 API が 401 ではなく 503 を返す ([77bbf4a](https://github.com/studio-design/studio-auth/commit/77bbf4a8485e475fdbc53d280f20bc054bb34afe))

## [0.11.1](https://github.com/studio-design/studio-auth/compare/sdk-v0.11.0...sdk-v0.11.1) (2026-12-15)


### Features

* **sdk:** declare request and request_uri on authorize and their not-supported errors ([96722ba](https://github.com/studio-design/studio-auth/commit/96722bad925723df2e525d9925d31997893fa4c5)), closes [#2876](https://github.com/studio-design/studio-auth/issues/2876)
* **sdk:** describe the Cache-Control of the SSO enforcement check ([0fa018c](https://github.com/studio-design/studio-auth/commit/0fa018c4bade3813896b5ba8eea81c1d42224408))
* **sdk:** describe the reauthentication challenge on organization administration ([5a54174](https://github.com/studio-design/studio-auth/commit/5a541747d193628356c464b081f7e4e365641ed2))
* **sdk:** describe the reauthentication challenge on the admin API ([a470820](https://github.com/studio-design/studio-auth/commit/a470820c8b64069e7717f87e865d154651cbfce5))
* SSO 強制判定 API の応答に、判定の値で長さを変えた Cache-Control を付ける ([f33befa](https://github.com/studio-design/studio-auth/commit/f33befa83a64d31ced85c17d970802a35fb03c82))


### Bug Fixes

* **deps:** update frontend minor/patch ([9649874](https://github.com/studio-design/studio-auth/commit/96498749721a956206a18503b900b1127ea098d2))
* **deps:** update frontend minor/patch ([67f4143](https://github.com/studio-design/studio-auth/commit/67f414323ee473f96c500ab13e2e9fac617c502d))
* **deps:** update frontend minor/patch ([5ef3f0c](https://github.com/studio-design/studio-auth/commit/5ef3f0c8b20e2b6c9a7215e724aae468e5b02541))
* **deps:** update frontend minor/patch ([3a5e56a](https://github.com/studio-design/studio-auth/commit/3a5e56a9c66603e748eb4b8c8842efda9e5f4284))
* **sdk:** describe how deactivating an organization affects its APIs and tokens ([02fbf18](https://github.com/studio-design/studio-auth/commit/02fbf18bcaad7177ac483020fb9ad8c741984ed9)), closes [#2764](https://github.com/studio-design/studio-auth/issues/2764)
* **sdk:** describe that introspection reflects deleting or disabling the issuing client ([ed50f16](https://github.com/studio-design/studio-auth/commit/ed50f16deda827cf4f7a9b819eb140b0c3c6a6c6)), closes [#2779](https://github.com/studio-design/studio-auth/issues/2779)
* **sdk:** describe the userinfo 401 for a token whose organization membership is gone ([c73d43c](https://github.com/studio-design/studio-auth/commit/c73d43ca2dff19a786bb7586197fc1b2e3c5a965)), closes [#2913](https://github.com/studio-design/studio-auth/issues/2913)
* **sdk:** forbid reusing an expired SSO enforcement result ([3802845](https://github.com/studio-design/studio-auth/commit/3802845c74a6d8f3520ab205a40abb6cd7a67801))

## [0.11.0](https://github.com/studio-design/studio-auth/compare/sdk-v0.10.0...sdk-v0.11.0) (2026-12-09)


### ⚠ BREAKING CHANGES

* **sdk:** the PHP SDK's getMemberMe() now returns OrganizationMemberMe, which the generator emits as its own class rather than a subclass of OrganizationMember. Code that types the result as OrganizationMember must switch to OrganizationMemberMe.

### Features

* **sdk:** add organization endpoints to list and revoke pending invitations ([d46c4e3](https://github.com/studio-design/studio-auth/commit/d46c4e3edcb2e3e0518f6150ea641600840f417e))
* **sdk:** add POST /admin/users/mfa-resets to remove a user's second factors ([83e838d](https://github.com/studio-design/studio-auth/commit/83e838d28efe09dd28012b285c3b8e2ded9e7494))
* **sdk:** declare the caller's capabilities on members/me ([6aeb1f4](https://github.com/studio-design/studio-auth/commit/6aeb1f4a1cfccf27b3c0f7effddf9a11f31fbd51))


### Bug Fixes

* **deps:** update frontend minor/patch ([14dd8cd](https://github.com/studio-design/studio-auth/commit/14dd8cd7389c0f1e87d911a53fb4ca348e3824f9))
* **deps:** update frontend minor/patch ([7aa4cea](https://github.com/studio-design/studio-auth/commit/7aa4ceab73143f2a65620787bec327c65f4ac65a))
* **sdk:** declare the validation and internal error problem shapes of POST /admin/users/mfa-resets ([f74943c](https://github.com/studio-design/studio-auth/commit/f74943c0729778738165db125855956d4758bedb))
* **sdk:** クライアント削除で、そのクライアントに発行したものだけを消し、他のログインを巻き込まない ([3beacbf](https://github.com/studio-design/studio-auth/commit/3beacbffd7bdfdebbeae0e19eddc798c27728a49))

## [0.10.0](https://github.com/studio-design/studio-auth/compare/sdk-v0.9.1...sdk-v0.10.0) (2026-12-05)


### ⚠ BREAKING CHANGES

* **sdk:** a request authenticating with client_assertion that names no usable client (client_id missing with an unreadable or malformed sub, or a client_id that fails the format) now gets 401 invalid_client instead of 400 invalid_request, except for Token Exchange. A client_id that differs from the registered value in spelling (for example case) is rejected.
* **sdk:** In the TS SDK, the error types InitiateAuthorizationErrors[400], HandleIdpCallbackErrors[400] and [403], EndSessionErrors[400] and EndSessionPostErrors[400] change from string to Problem Details. A call that sends `Accept: text/html` still gets a string at runtime. The PHP SDK only gains the CallbackProblemDetails model.

### Features

* **sdk:** add acr and auth_time to the introspection response ([d7589a7](https://github.com/studio-design/studio-auth/commit/d7589a7aa4bed530a0c531ac65f5c2e823da3af4))
* **sdk:** add the organization-member endpoints that read and update an organization's authentication policy ([cdd7c9a](https://github.com/studio-design/studio-auth/commit/cdd7c9a0fe71bf3adea0c34a78b7091fde2ea931))
* SSO ログインに acr を発行し、アクセストークンと introspection に acr / auth_time を載せる ([95ef3cf](https://github.com/studio-design/studio-auth/commit/95ef3cf502bf20857fbd7510fecac663cb764a0b))


### Bug Fixes

* **sdk:** declare application/problem+json on browser endpoint error responses ([2a7e90a](https://github.com/studio-design/studio-auth/commit/2a7e90a4d994efb00947f165ffb91e4c4e5b5290))
* **sdk:** declare the extension members of browser endpoint 400 errors ([4f72139](https://github.com/studio-design/studio-auth/commit/4f7213977de7289f9ddfdda768ac8c9b95c31f32))
* **sdk:** make client_id optional with a client assertion on the token, revoke and introspect endpoints ([57ae43a](https://github.com/studio-design/studio-auth/commit/57ae43af2482029fb3d5f3950c368c084643b1d5))
* **sdk:** state that client_id is required with a client assertion over 8192 bytes ([cf06ed2](https://github.com/studio-design/studio-auth/commit/cf06ed2e50a932a64014d3062412d58331db23b3))

## [0.9.1](https://github.com/studio-design/studio-auth/compare/sdk-v0.9.0...sdk-v0.9.1) (2026-12-03)


### Features

* **sdk:** add the admin endpoint that updates an organization's authentication policy ([874752d](https://github.com/studio-design/studio-auth/commit/874752d4fab37533f58b1d35d8a8f5a6c168f0c3))

## [0.9.0](https://github.com/studio-design/studio-auth/compare/sdk-v0.8.5...sdk-v0.9.0) (2026-12-03)


### ⚠ BREAKING CHANGES

* **sdk:** ProblemDetails getters other than getType() now return nullable types.
* **sdk:** the prompt parameter of the authorize request is a string instead of the generated Prompt enum. Pass "login" or "none" where the enum case was passed. prompt_values_supported is a list of strings, so clients must ignore values they do not know.
* **sdk:** in the TypeScript SDK the 500 and 503 error types of every operation narrow from ProblemDetails to InternalErrorProblemDetails and ServiceUnavailableProblemDetails, so a plain ProblemDetails value no longer type-checks there. The PHP SDK gains two models; getProblem() still returns ProblemDetails.
* **sdk:** ProblemDetails no longer has instance. The PHP SDK loses getInstance() / setInstance() and the TS SDK loses the instance member. Use trace_id to correlate an error with logs and support.
* **sdk:** /oauth/token now answers a rejected request with application/json ({"error","error_description"}, RFC 6749 section 5.2) instead of application/problem+json. type, title, errors and invalid_params are no longer returned for these 400s, and ApiException::getProblem() returns null for them; read the error code from getResponseBody(). A request without any client credential is now 401 invalid_client instead of 400, and a request whose only invalid parameter is scope is 400 invalid_scope.
* **sdk:** /oauth/revoke and /oauth/introspect now answer a rejected request with application/json {"error": "invalid_request", "error_description": ...} (RFC 6749 section 5.2) instead of application/problem+json. type, title, errors and invalid_params are no longer returned for these 400s, and ApiException::getProblem() returns null for them; read the error code from getResponseBody(). A Basic header with an empty secret or an invalid client_id is now 401 invalid_client instead of 400.
* **sdk:** the TS type of these fields is no longer optional, and the PHP getter getDomainType() returns a non-nullable OrganizationMemberDomainType.
* **sdk:** error_description on TokenErrorResponse, IntrospectErrorResponse, RevokeErrorResponse and the UserInfo 401/403 bodies is no longer optional in the TS types, and the PHP getters getErrorDescription() return a non-nullable string.
* **sdk:** the TS types of these fields are no longer optional, and the PHP getters of the newly required non-null fields (discovery members, is_sso_enforced) return non-nullable types.
* **sdk:** in the TypeScript SDK the 422 error type of authorize and every 429 error type gain required members (state, client_redirect_uri, retry_after_seconds, burst_limit), so a value typed as the base ProblemDetails is no longer assignable to them.
* **sdk:** in the TypeScript SDK the error types of these responses gain required members (for example organization_id), so a value typed as the base ProblemDetails is no longer assignable to them.
* **sdk:** in the TypeScript SDK the 400 error type of these operations becomes ValidationProblemDetails with errors and invalid_params required, so a value typed as the base ProblemDetails is no longer assignable to it.

### Features

* **sdk:** accept prompt as a space-delimited list ([7767c33](https://github.com/studio-design/studio-auth/commit/7767c33a0ae1a72d0667b1b747b0d7b132f0b513))
* **sdk:** accept prompt=consent while MCP clients are enabled ([5e9ab45](https://github.com/studio-design/studio-auth/commit/5e9ab45c1d7ecd23dde41c5157db24824991d8cf))
* **sdk:** declare 429 on the sso-enforcement check endpoint ([704f206](https://github.com/studio-design/studio-auth/commit/704f20689f58669981bd096ceeca6d5db439068b))
* **sdk:** declare errors and invalid_params as required on validation 400s ([d0065d3](https://github.com/studio-design/studio-auth/commit/d0065d3cb6405efb2d2d85d49b7b5ba1545f37eb))
* **sdk:** declare the extension members of 500 and 503 problems ([e52b492](https://github.com/studio-design/studio-auth/commit/e52b492bfac3b61b12a2fc28f9890c0117217fd4))
* **sdk:** declare the extension members of authorize and rate limit problems ([b8f7c19](https://github.com/studio-design/studio-auth/commit/b8f7c19a19d8eda74d6e09c2c889b13c89590ecd))
* **sdk:** declare the extension members of organization, member, invitation and client problems ([dd380d5](https://github.com/studio-design/studio-auth/commit/dd380d5ad9e3dbddbf2c632482f11478c130c7e3))
* **sdk:** describe the admin endpoint that reads an organization's MFA requirement ([dfd31db](https://github.com/studio-design/studio-auth/commit/dfd31dba054140182e446a2ce1e5b56e1564b9be))
* **sdk:** document error=studio_authorization_request_expired on the callback redirect ([f0fbd99](https://github.com/studio-design/studio-auth/commit/f0fbd99a6e80cfee81d677935171aa0a8defd2bb))
* **sdk:** document unauthorized_client on the authorize redirect ([9083ec8](https://github.com/studio-design/studio-auth/commit/9083ec8e36be30120d502341a33d8cdb038cc7ac))
* **sdk:** read Problem Details leniently and expose extension members in the PHP SDK ([8a2db16](https://github.com/studio-design/studio-auth/commit/8a2db16f0f4fc7010a8a984ad78f41f07807173a))
* **sdk:** register a login start URI per client through the admin API ([fd7baa5](https://github.com/studio-design/studio-auth/commit/fd7baa5d9b3648cab37bcdcfde9f7a777f19d6ed))
* クライアントごとにログイン開始 URL（login_start_uri）を admin API で登録できるようにする（[#2482](https://github.com/studio-design/studio-auth/issues/2482)） ([b2fb2c1](https://github.com/studio-design/studio-auth/commit/b2fb2c1278442679fdef0dbd67d4053838e85cd0))
* 期限切れの認可リクエストへの callback を、許可したクライアントへエラーで返す（フラグ既定 OFF、[#2482](https://github.com/studio-design/studio-auth/issues/2482)） ([352e860](https://github.com/studio-design/studio-auth/commit/352e860fed6b407f5abc9df4062014a80e85a62a))


### Bug Fixes

* **deps:** update frontend minor/patch ([45c27a1](https://github.com/studio-design/studio-auth/commit/45c27a1eb70aa36934bd6b445213d96917b4d20f))
* **deps:** update frontend minor/patch ([5879217](https://github.com/studio-design/studio-auth/commit/5879217a3fa6021ac57cea559a64dbc26d98ecf0))
* resolve Biome lint findings in JS, TS and CSS ([62d00ec](https://github.com/studio-design/studio-auth/commit/62d00ec57c3d147a535cd46ec21d9f98851d7014)), closes [#2551](https://github.com/studio-design/studio-auth/issues/2551)
* **sdk:** answer rejected revoke and introspect requests in the RFC 6749 format ([b8a096a](https://github.com/studio-design/studio-auth/commit/b8a096a620b58489178b3c17593cf9f188ce6e12))
* **sdk:** answer rejected token requests in the RFC 6749 format ([c841ce9](https://github.com/studio-design/studio-auth/commit/c841ce9dab9802c4db00f95a49374732274da015))
* **sdk:** declare always-returned success response fields as required ([a7da794](https://github.com/studio-design/studio-auth/commit/a7da794047d886848624372bd21e0e2d3edb8067))
* **sdk:** ignore unknown token_type_hint values on revoke and introspect ([c3b6c69](https://github.com/studio-design/studio-auth/commit/c3b6c69c78dfc2baabfef116923e7f7d77ead391))
* **sdk:** require avatar_src, last_access and domain_type on OrganizationMember ([07369d4](https://github.com/studio-design/studio-auth/commit/07369d44bead93496358b7355f0c66051df5d28b))
* **sdk:** require error_description on OAuth JSON error responses ([eba8c59](https://github.com/studio-design/studio-auth/commit/eba8c59bf7825beb1ac6175200d7af89f4888ccb))
* **sdk:** send a Basic challenge on every 401 from the token endpoint ([83b4efd](https://github.com/studio-design/studio-auth/commit/83b4efd119dcd35af1ede696cdd75ade2728e201))
* **sdk:** stop returning instance in Problem Details ([d7564e5](https://github.com/studio-design/studio-auth/commit/d7564e599aa8ead0624b31cc108fd2cb44f28c69))
* **token:** token exchange で交換先 API の scope だけを発行する ([18f30ef](https://github.com/studio-design/studio-auth/commit/18f30ef96ed7b1b46b4490704e1d4a6c104e9d6b))

## [0.8.5](https://github.com/studio-design/studio-auth/compare/sdk-v0.8.4...sdk-v0.8.5) (2026-11-22)


### Features

* **oauth:** ui_locales で画面の言語を指定できるようにする ([d187ef0](https://github.com/studio-design/studio-auth/commit/d187ef0e2395fc01de971705269664d01f8a5758))
* **sdk:** accept ui_locales on authorize and advertise ui_locales_supported ([55f0d20](https://github.com/studio-design/studio-auth/commit/55f0d204580901e329149368005fdb6ad5d83598))

## [0.8.4](https://github.com/studio-design/studio-auth/compare/sdk-v0.8.3...sdk-v0.8.4) (2026-11-17)


### Features

* introspect で sub のユーザーが存在しないトークンを active:false にし、監査アクション user.deleted を読めるようにする（[#2490](https://github.com/studio-design/studio-auth/issues/2490)） ([1f557c5](https://github.com/studio-design/studio-auth/commit/1f557c5ec714dd2a0a4ac69b35eaee850950a194))

## [0.8.3](https://github.com/studio-design/studio-auth/compare/sdk-v0.8.2...sdk-v0.8.3) (2026-11-13)


### Features

* CIMD のクライアントを admin API から削除・編集できないようにし、応答で見分けられるようにする（[#2398](https://github.com/studio-design/studio-auth/issues/2398)） ([1a50e89](https://github.com/studio-design/studio-auth/commit/1a50e89bd9ee7d37906d2fe21afb54b33cd4df87))
* **sdk:** expose client_id_metadata_url on the admin client responses ([4b9f51a](https://github.com/studio-design/studio-auth/commit/4b9f51a170858bc9146b2ccd2edb7d93f7ae4dd2)), closes [#2398](https://github.com/studio-design/studio-auth/issues/2398)
* **sdk:** refuse to delete or edit Client ID Metadata Document clients through the admin API ([532342a](https://github.com/studio-design/studio-auth/commit/532342ae12ca5650bd1aec6abe39acd3112f0610)), closes [#2398](https://github.com/studio-design/studio-auth/issues/2398)


### Bug Fixes

* **sdk:** document that max_age is forwarded upstream capped at 86399 seconds ([dc63e52](https://github.com/studio-design/studio-auth/commit/dc63e52286950fa7026d73c3a01e6f18a77d555b))
* WorkOS へ 30 日の max_age を送らず、Entra ID の OIDC 接続で SSO ログインできるようにする ([eb96998](https://github.com/studio-design/studio-auth/commit/eb96998468e77e4009bdebb6d268bc917db61f79))

## [0.8.2](https://github.com/studio-design/studio-auth/compare/sdk-v0.8.1...sdk-v0.8.2) (2026-11-11)


### Features

* **sdk:** document 422 member-directory-managed on member removal ([e275a34](https://github.com/studio-design/studio-auth/commit/e275a34030239522b271a24a7007defdea6a6125))
* ディレクトリ管理のメンバーの削除を 422 member-directory-managed で返す ([5ba0607](https://github.com/studio-design/studio-auth/commit/5ba06071f752c5f76981069cc61c6b8f93a401ca))

## [0.8.1](https://github.com/studio-design/studio-auth/compare/sdk-v0.8.0...sdk-v0.8.1) (2026-11-10)


### Features

* CIMD の URL client_id を authorize と refresh で解決する（[#2312](https://github.com/studio-design/studio-auth/issues/2312)、フラグ内） ([22b6f1f](https://github.com/studio-design/studio-auth/commit/22b6f1ff708b40aa33ab91a01db1b49a2340bebe))
* MCP サーバーのアクセストークンを studio-api 向けに交換する（[#2313](https://github.com/studio-design/studio-auth/issues/2313)、フラグ内） ([30a49f2](https://github.com/studio-design/studio-auth/commit/30a49f28f8d698ef12aba784d97bdb5694fd26c9))
* **oauth:** MCP の public client を flag の裏で token エンドポイントと admin API に受け入れる ([eba8058](https://github.com/studio-design/studio-auth/commit/eba80582d4b70f696cc2ce280d95234be8a1ec93))
* **oauth:** 第三者の MCP クライアントには、認可コードを出す前に同意画面を挟む ([1d4e743](https://github.com/studio-design/studio-auth/commit/1d4e743e2e2a6191af9ecc51ddb817a9de591137))
* **sdk:** accept a Client ID Metadata Document URL as client_id on authorize and token ([889fb75](https://github.com/studio-design/studio-auth/commit/889fb75e12f7e79bdec4fb9226e106569d7ada53))
* **sdk:** add GET organization member endpoints for the user and admin APIs ([57df2a0](https://github.com/studio-design/studio-auth/commit/57df2a09cc14db3e11c0c336729a48282e44584a))
* **sdk:** advertise client_id_metadata_document_supported behind auth.mcp_clients.enabled ([8039549](https://github.com/studio-design/studio-auth/commit/8039549c4f70244e4f1ce4507185beb751ff4603))
* **sdk:** authenticate public clients at the token endpoint behind auth.mcp_clients.enabled ([c69e5a5](https://github.com/studio-design/studio-auth/commit/c69e5a5995bb607c5b44be2c8f6bb6c767b0d1e3))
* **sdk:** describe login_required for non-SSO sessions whose email domain belongs to an SSO-enforced organization ([4f13157](https://github.com/studio-design/studio-auth/commit/4f131572880a4e8b3fd96c36524d7ff6a5c6b0b8))
* **sdk:** describe picker re-authentication at the SSO-enforced organization that owns the user's email domain ([1e195a9](https://github.com/studio-design/studio-auth/commit/1e195a93ac73806eb4a53bae169127d3782b8f2f))
* **sdk:** document error_reason=organization_membership_denied on the callback's membership rejection ([b72e598](https://github.com/studio-design/studio-auth/commit/b72e598601fc63da84ebd04bd2958789f4d7dc0f))
* **sdk:** document the consent screen redirect and consent_required ([e178dfb](https://github.com/studio-design/studio-auth/commit/e178dfbbbee0abb202437b7aa4928656b32d40c8))
* **sdk:** exchange MCP access tokens for studio-api tokens behind auth.token_exchange.enabled ([5df15f4](https://github.com/studio-design/studio-auth/commit/5df15f4ffc0c015507c045584ea56b7c779149e2))
* **sdk:** let admins register public clients behind auth.mcp_clients.enabled ([270cc6e](https://github.com/studio-design/studio-auth/commit/270cc6ec6431c8a35978763f8bc4efe0269cd5f2))
* **sdk:** register token-exchange clients with a resource_indicator through the admin API ([2188c6c](https://github.com/studio-design/studio-auth/commit/2188c6c97da325ca7ca8ace43b5fa2dc0ff518b0))
* token-exchange 用のクライアントを admin API で登録できるようにする（[#2313](https://github.com/studio-design/studio-auth/issues/2313)、フラグ内） ([d77b259](https://github.com/studio-design/studio-auth/commit/d77b259be06642b69224e3988ea43f100e895b6f))
* 組織メンバーでない拒否のリダイレクトに error_reason を付ける ([7db8620](https://github.com/studio-design/studio-auth/commit/7db86204c304c7c24164a3b0f9b9bc22dd3d68b2))
* 組織メンバーを 1 人取得する GET（ユーザー用・管理者用）を追加する ([52d3a34](https://github.com/studio-design/studio-auth/commit/52d3a3453002cea546be9e5300cd4fe3e356d75b))
* 組織選択画面でもメールドメインの SSO 強制組織で再認証させる（フラグの裏、[#2366](https://github.com/studio-design/studio-auth/issues/2366) の続き） ([775a9a9](https://github.com/studio-design/studio-auth/commit/775a9a930a81f9370f4ee9b5309300c8dc2eb385))

## [0.8.0](https://github.com/studio-design/studio-auth/compare/sdk-v0.7.9...sdk-v0.8.0) (2026-11-06)


### ⚠ BREAKING CHANGES

* **sdk:** Organization (and MyOrganization, which includes it) gains the required member is_audit_forwarding_enabled. Typed fixtures and mocks that build these objects must supply it.

### Features

* **oauth:** RFC 8707 の resource を受け取りアクセストークンの aud にする（MCP フラグの裏） ([6f63a69](https://github.com/studio-design/studio-auth/commit/6f63a696e195c39368171847871f82d297d56f22))
* **sdk:** accept is_audit_forwarding_enabled on PATCH /admin/organizations/{organization_id} ([6e00c36](https://github.com/studio-design/studio-auth/commit/6e00c36ccf27fb8ed5e204552a6a7dd83fbae57a))
* **sdk:** add is_audit_forwarding_enabled to the Organization schema ([2756802](https://github.com/studio-design/studio-auth/commit/27568028f7b10ca32e2b7644dd40d06f1b773a71))
* **sdk:** describe resource indicators and invalid_target for authorize and token ([ad41307](https://github.com/studio-design/studio-auth/commit/ad41307483fb0c22115f0dc16f151eb27ef9139b))
* **sdk:** describe the 403 for the audit_log admin portal intent without forwarding opt-in ([8ab7971](https://github.com/studio-design/studio-auth/commit/8ab79713b6fec3bba12dd43f796786a85bc493f3))

## [0.7.9](https://github.com/studio-design/studio-auth/compare/sdk-v0.7.8...sdk-v0.7.9) (2026-11-05)


### Features

* **sdk:** allow Guzzle 8 and PSR-7 3 ([7af9ee8](https://github.com/studio-design/studio-auth/commit/7af9ee89d2fdcd795b70c3c1f616ec9fb7dabfeb)), closes [#1722](https://github.com/studio-design/studio-auth/issues/1722)


### Bug Fixes

* **sdk:** convert Guzzle 8 transport exceptions to ApiException ([b56ace1](https://github.com/studio-design/studio-auth/commit/b56ace12403a83595726ee7d5b8e794a9808efc6)), closes [#1722](https://github.com/studio-design/studio-auth/issues/1722)
* **sdk:** encode JSON request bodies without the Utils helper Guzzle 8 removed ([d8cd98f](https://github.com/studio-design/studio-auth/commit/d8cd98f735f765d3878bce949bbd30a62c98a9cc))
* **sdk:** Guzzle 8 で JSON 本文を送る操作が落ちる問題を直す ([52759aa](https://github.com/studio-design/studio-auth/commit/52759aa22ba145fe9d656f08b69cef9cb8b72768))
* **sdk:** guzzle 8 の通信例外を ApiException に変換し、guzzle 8 / psr7 3 を許容する ([c0e4ffb](https://github.com/studio-design/studio-auth/commit/c0e4ffbea6253c219bfd971faac71f7ddaa76652))

## [0.7.8](https://github.com/studio-design/studio-auth/compare/sdk-v0.7.7...sdk-v0.7.8) (2026-11-05)


### Features

* RFC 8414 の discovery パスを追加し、認可応答に RFC 9207 の iss を付ける ([1962c71](https://github.com/studio-design/studio-auth/commit/1962c712d82fafda7da6b8bbe5fb30cf61126b54))
* **sdk:** describe the RFC 8414 metadata path and the RFC 9207 iss support flag ([cfbb215](https://github.com/studio-design/studio-auth/commit/cfbb215f908c05086b6bbe1600b1ff5806448440))
* **sdk:** let readers recognize the MCP enum values before any writer emits them ([a57c478](https://github.com/studio-design/studio-auth/commit/a57c4786ac369327fab7521ee3745374a8559b49))
* **sdk:** MCP 対応で使う enum の値を、読み取り側だけ先に追加する ([e072cf0](https://github.com/studio-design/studio-auth/commit/e072cf04173105f7d0118797f576cd9e8c61d945))


### Bug Fixes

* **sdk:** count characters, not bytes, in PHP SDK parameter length checks ([e392247](https://github.com/studio-design/studio-auth/commit/e3922474cc7dc4bb857f811cbfdf30a92998150e))

## [0.7.7](https://github.com/studio-design/studio-auth/compare/sdk-v0.7.6...sdk-v0.7.7) (2026-10-30)


### Features

* **sdk:** add idp_application_id to the admin client schemas ([3f7bd22](https://github.com/studio-design/studio-auth/commit/3f7bd221477b666cd5557fbc2c8aa2977ca861e2))
* **sdk:** build the security settings page URL in the PHP SDK ([1de442d](https://github.com/studio-design/studio-auth/commit/1de442da49c70cb0e5564d41f24e526f5e58dec4))

## [0.7.6](https://github.com/studio-design/studio-auth/compare/sdk-v0.7.5...sdk-v0.7.6) (2026-10-30)


### Bug Fixes

* 組織 API でアクセストークンの org_id と操作先の組織の一致を要求する ([f6d80c6](https://github.com/studio-design/studio-auth/commit/f6d80c64426f6c9d8962830039b7dfd6a79a0b4d))

## [0.7.5](https://github.com/studio-design/studio-auth/compare/sdk-v0.7.4...sdk-v0.7.5) (2026-10-23)


### Features

* authorize で grant の登録を見て、コード交換で現在の allowed_scopes に縮める ([bc4aaf1](https://github.com/studio-design/studio-auth/commit/bc4aaf15ab1f549ac547f48e1e071f5a82e368b5))
* **sdk:** reject /oauth/authorize with unauthorized_client when authorization_code is not registered ([910f6e5](https://github.com/studio-design/studio-auth/commit/910f6e5406614974a62e534a6b55af09ea001629))


### Bug Fixes

* callback が RP へ転送する error_description を error ごとの固定文にする ([6d85a69](https://github.com/studio-design/studio-auth/commit/6d85a69b410d53a442b2b7ee6b1c7351a22784bf))
* 未知の grant_type に unsupported_grant_type を返す ([9ef1e7e](https://github.com/studio-design/studio-auth/commit/9ef1e7eae6d57504f3a0e71a8308b768aea1e53f))

## [0.7.4](https://github.com/studio-design/studio-auth/compare/sdk-v0.7.3...sdk-v0.7.4) (2026-10-20)


### Features

* **sdk:** add CRC-32C and RFC 7638 thumbprint helpers for client assertions ([1bd03dd](https://github.com/studio-design/studio-auth/commit/1bd03dd1f73d80c816b3f8e6cb2aa0cbbdf7b43c))
* **sdk:** add shared KMS operation deadlines ([9850285](https://github.com/studio-design/studio-auth/commit/9850285409ab0d62109d24b01294a59a2fbd2ab7))
* **sdk:** build private_key_jwt client assertions with a pluggable signer ([42fa832](https://github.com/studio-design/studio-auth/commit/42fa832d972c379f801b1ad1faaec26e863ab3d0))
* **sdk:** convert Cloud KMS PEM public keys to P-256 JWKs with thumbprint kids ([f431171](https://github.com/studio-design/studio-auth/commit/f4311711da1093c38149df3d33d7fec12b3f0e92))
* **sdk:** PHP SDK で private_key_jwt の client assertion を Cloud KMS で署名できるようにする ([6100d70](https://github.com/studio-design/studio-auth/commit/6100d700084b0c3ad691fbc982d224ec607093d7))
* **sdk:** sign client assertions with Cloud KMS and publish key versions as a JWKS ([b89e0d6](https://github.com/studio-design/studio-auth/commit/b89e0d63a07004c569576ddf41620ea4be77d7d4))


### Bug Fixes

* **sdk:** bound KMS RPCs and paginated inventory calls ([149fc00](https://github.com/studio-design/studio-auth/commit/149fc00252344d701db7fb08f1f25de53f296520))
* **sdk:** reject Cloud KMS public keys returned for another key version ([5266d5b](https://github.com/studio-design/studio-auth/commit/5266d5b1a734f1ab0728bdab23fc49002d200faa))
* ログアウトで client_id が id_token_hint の発行先と食い違うリクエストを 400 で拒否する ([ca17079](https://github.com/studio-design/studio-auth/commit/ca170793309cb587869c6fd9adcd40fb95ec3d85))
* 組織から外されたユーザーの org_id 付きアクセストークンを introspection で inactive にする ([8f38739](https://github.com/studio-design/studio-auth/commit/8f387399f058de46cb41efc1832e6b1acc9514ee))

## [0.7.3](https://github.com/studio-design/studio-auth/compare/sdk-v0.7.2...sdk-v0.7.3) (2026-10-20)


### Features

* introspect / revoke で private_key_jwt のクライアント認証を受け付ける ([660dc04](https://github.com/studio-design/studio-auth/commit/660dc046a6fad1cb9f0569fc2f188fb9828568b8))
* **sdk:** accept private_key_jwt client assertions on introspect and revoke ([31a5b0a](https://github.com/studio-design/studio-auth/commit/31a5b0aaef10f002fd9938bb1582351c73fd48fc))
* **sdk:** advertise client assertion signing algorithms in discovery ([88bfa1f](https://github.com/studio-design/studio-auth/commit/88bfa1fb576dbb9c78d03178cad659b774d710ed))


### Bug Fixes

* discovery に token / introspection / revocation の *_auth_signing_alg_values_supported を出す ([ae272b7](https://github.com/studio-design/studio-auth/commit/ae272b7054e319e81753609921d6967f110bc3b1))

## [0.7.2](https://github.com/studio-design/studio-auth/compare/sdk-v0.7.1...sdk-v0.7.2) (2026-10-18)


### Features

* id_token_hint が無いか現在の OP セッションと一致しないログアウトで End-User に確認する ([87df58c](https://github.com/studio-design/studio-auth/commit/87df58c0e35da03a77856bda2a9a6f9987d2542c))


### Bug Fixes

* nbf 付き client assertion の未来 iat をサーバの時計に対して拒否する ([0ab837f](https://github.com/studio-design/studio-auth/commit/0ab837f4706270d4435b1752d4431f92acd996c5))

## [0.7.1](https://github.com/studio-design/studio-auth/compare/sdk-v0.7.0...sdk-v0.7.1) (2026-10-17)


### Features

* Admin API で jwks_uri を指定して private_key_jwt のクライアントを登録できるようにする ([b9cd927](https://github.com/studio-design/studio-auth/commit/b9cd9277c9899988ab48d368f88818b19df2e3d7))
* private_key_jwt のクライアントを、ドメイン層を通して secret 無しで作成できるようにする ([7ae68fe](https://github.com/studio-design/studio-auth/commit/7ae68fe8e153d43a7c601a66642ece28adc86b34))
* **sdk:** accept jwks_uri when registering a private_key_jwt client ([322b973](https://github.com/studio-design/studio-auth/commit/322b9732fd38b69a2c83b8a0cac0b369c0cb3a4b))
* **sdk:** describe private_key_jwt key registration on the admin client API ([90fa04b](https://github.com/studio-design/studio-auth/commit/90fa04bdbb36e9b861aaefe1a9251e8418612c65))

## [0.7.0](https://github.com/studio-design/studio-auth/compare/sdk-v0.6.4...sdk-v0.7.0) (2026-10-14)


### ⚠ BREAKING CHANGES

* **sdk:** wire payloads are unchanged; the declared TypeScript property `IntrospectResponse.username` and the PHP SDK accessors `getUsername()` / `setUsername()` are removed. studio-api reads getActive / getOrgId / getSub only. 0.x + bump-minor-pre-major lands this as sdk 0.6.4 → 0.7.0.

### Bug Fixes

* **sdk:** describe revoke as refresh-token-only and introspect as access-token-only ([964cd39](https://github.com/studio-design/studio-auth/commit/964cd39c5ace4ec8e62875a9cec34d2624c3c107)), closes [#2022](https://github.com/studio-design/studio-auth/issues/2022)
* **sdk:** drop the username member from the introspection response ([3830583](https://github.com/studio-design/studio-auth/commit/38305832739e1aecd7b22a4cf3cadf555cb4b191))

## [0.6.4](https://github.com/studio-design/studio-auth/compare/sdk-v0.6.3...sdk-v0.6.4) (2026-09-28)


### Features

* **sdk:** /oauth/authorize に max_age パラメータを追加する ([a161343](https://github.com/studio-design/studio-auth/commit/a16134318d5bb05fbf1160bd1627a14d9c494b75))


### Bug Fixes

* **sdk:** callback の max_age 説明にフロー内認証の扱いを追記する ([f1f86b4](https://github.com/studio-design/studio-auth/commit/f1f86b42287a3e381c2d3bce3e055df73978984d))
* **sdk:** 能動認証時刻が不明なセッションは max_age 指定時に再認証になることを説明する ([c80a297](https://github.com/studio-design/studio-auth/commit/c80a297937ef9675710360c22e3507defa7e2912))

## [0.6.3](https://github.com/studio-design/studio-auth/compare/sdk-v0.6.2...sdk-v0.6.3) (2026-09-16)


### Bug Fixes

* token エンドポイントで grant の発行先クライアントと認証済みクライアントを照合する ([b70b56f](https://github.com/studio-design/studio-auth/commit/b70b56fb7707418f2971fcd498c053f42fa294a6))

## [0.6.2](https://github.com/studio-design/studio-auth/compare/sdk-v0.6.1...sdk-v0.6.2) (2026-09-08)


### Bug Fixes

* **sdk:** raise the callback state length limit to 1024 ([0fa242d](https://github.com/studio-design/studio-auth/commit/0fa242d8716aef173060c9cff010fe8c94012238)), closes [#1777](https://github.com/studio-design/studio-auth/issues/1777)

## [0.6.1](https://github.com/studio-design/studio-auth/compare/sdk-v0.6.0...sdk-v0.6.1) (2026-09-04)


### Features

* /oauth/authorize に screen_hint を追加し WorkOS AuthKit へパススルーする ([40567d7](https://github.com/studio-design/studio-auth/commit/40567d738a4d05082df4ed613c846b76aa773b6d))
* **sdk:** add screen_hint parameter to /oauth/authorize ([cf9b10d](https://github.com/studio-design/studio-auth/commit/cf9b10d828d76fdc01d7fe3d3d81f9c93a22350f))


### Bug Fixes

* **sdk:** correct overstated claims in the screen_hint contract ([fb9ef21](https://github.com/studio-design/studio-auth/commit/fb9ef213cd676c4896a71ceb780d4fece5b1a7ef))

## [0.6.0](https://github.com/studio-design/studio-auth/compare/sdk-v0.5.0...sdk-v0.6.0) (2026-09-03)


### ⚠ BREAKING CHANGES

* **sdk:** the generated SDK now types these against named enums instead of string — Client / AdminClientCreateRequest / AdminClientUpdateRequest / AdminClientCreatedResponse (client_type, allowed_scopes, grant_types_supported, token_endpoint_auth_method), JsonWebKey (kty, use, alg), MyOrganization (domain_verification_status, sso_connection_status), AdminPortalSessionCreateRequest (intent), OpenIDProviderMetadataResponse (subject_types_supported, prompt_values_supported), and the members-list `sort_by` / `sort_order` arguments. The matching `*_ALLOWABLE_VALUES` constants and `get*AllowableValues()` helpers are gone; read the enum cases instead. studio-api requires ^0.3.0 (locked at v0.3.3), so it does not pick this up until that constraint is raised deliberately.

### Features

* **sdk:** extract inline spec enums into leaf schemas ([9977f28](https://github.com/studio-design/studio-auth/commit/9977f280690f7c493ed5209cef398cb9ebd6b8b0))


### Bug Fixes

* **sdk:** document that invitation_token bypasses silent SSO ([18687cc](https://github.com/studio-design/studio-auth/commit/18687ccea5276e255ce44c19c04dfc5b442cccb1))
* **sdk:** document the access_denied redirect for a rejected organization binding ([932bb7c](https://github.com/studio-design/studio-auth/commit/932bb7c84b815b69c891f2c238792072c92f7daa))
* **sdk:** document the membership rejection on the organization_id parameter ([7cb278e](https://github.com/studio-design/studio-auth/commit/7cb278ed0185c8a148bf1b5aaa4b0a4e3a3827f9))
* **sdk:** document when the authorize context parameter reaches the IdP ([a6dad76](https://github.com/studio-design/studio-auth/commit/a6dad769140d4906ae1535766f8c2ae24a54bf60)), closes [#1692](https://github.com/studio-design/studio-auth/issues/1692)
* **sdk:** exclude prompt=none from the context IdP-redirect examples ([133fa08](https://github.com/studio-design/studio-auth/commit/133fa087f84b984b0b0f923e44b8c540b7a4f9ab))
* **sdk:** scope the access_denied membership rejection to the non-SSO login path ([16cd4cc](https://github.com/studio-design/studio-auth/commit/16cd4cc4b9623cbfb8bd816271fe9250a288fd7c))
* **sdk:** scope the invitation interaction_required to a live session ([6812905](https://github.com/studio-design/studio-auth/commit/68129054fdc7975f654ff2aaa0b8f511fce6912a))
* **sdk:** scope the invitation trigger on the interaction_required code ([2307c67](https://github.com/studio-design/studio-auth/commit/2307c6737a6e91dd71731b40ebf40d726fa9aede))

## [0.5.0](https://github.com/studio-design/studio-auth/compare/sdk-v0.4.0...sdk-v0.5.0) (2026-08-27)


### ⚠ BREAKING CHANGES

* **sdk:** the pending-authentication lookup operation and the PENDING_AUTHENTICATION_TOKEN grant type are gone from the SDK.

### Features

* add the pending-authentication-token grant to /oauth/token ([#1645](https://github.com/studio-design/studio-auth/issues/1645)) ([9cb6583](https://github.com/studio-design/studio-auth/commit/9cb6583b69011d4f3c0abd3a9e575bb9d7f796e4))
* look up organization candidates for a pending authentication token ([#1646](https://github.com/studio-design/studio-auth/issues/1646)) ([7e062e7](https://github.com/studio-design/studio-auth/commit/7e062e794c07184bd5228f2e1114c358f58035e5))
* render the organization picker on the authorization server ([#1647](https://github.com/studio-design/studio-auth/issues/1647)) ([cb7be38](https://github.com/studio-design/studio-auth/commit/cb7be3841190190f9ba47fe85c9448e7ea03eba7))
* **sdk:** add the pending-authentication-token grant to the token spec ([2865361](https://github.com/studio-design/studio-auth/commit/2865361dde9ac5fd6744851e94e714ac41aa0a7d))
* **sdk:** document organization_selection_required on the authorize redirect ([5f97773](https://github.com/studio-design/studio-auth/commit/5f97773573e9b8f985903bfc1ddbe51f12262398))
* **sdk:** document the 429 on the WorkOS webhook path ([fa3760b](https://github.com/studio-design/studio-auth/commit/fa3760b5566088814646a61a52c3bfd3b8608117)), closes [#1646](https://github.com/studio-design/studio-auth/issues/1646)
* **sdk:** document the pending-authentication lookup endpoint ([980ab23](https://github.com/studio-design/studio-auth/commit/980ab2314343aae390619e72854ce5e2d5273364)), closes [#1646](https://github.com/studio-design/studio-auth/issues/1646)
* **sdk:** document the rate limit on the pending-authentication lookup ([8161b8b](https://github.com/studio-design/studio-auth/commit/8161b8b570feb7f0cc1be6297f59e789351544cd)), closes [#1646](https://github.com/studio-design/studio-auth/issues/1646)
* **sdk:** remove the pending-authentication lookup endpoint and grant ([84e557e](https://github.com/studio-design/studio-auth/commit/84e557ee1703d2f66bb241bf27de337ee0758744))
* **sdk:** return the standard interaction_required instead of a custom code ([e9e891d](https://github.com/studio-design/studio-auth/commit/e9e891da8c75163547aaefcad66e051d5a817335))


### Bug Fixes

* **sdk:** correct the Referrer-Policy contract and state the BFF obligations ([142b571](https://github.com/studio-design/studio-auth/commit/142b571df4f59a9e9668e8c870ae9ec436b82e30))

## [0.4.0](https://github.com/studio-design/studio-auth/compare/sdk-v0.3.3...sdk-v0.4.0) (2026-08-07)


### ⚠ BREAKING CHANGES

* **sdk:** reading a response gets strictly easier, but constructing one does not. In the TS SDK type / title / status / detail / instance stop being optional and trace_id / correlation_id / service_tag / occurred_at / log_reference appear as required members, so consumer fixtures, mocks and object literals typed as ProblemDetails no longer compile until every member is supplied; the same holds for OrganizationMemberUser's name / given_name / family_name, which go from `string | null | undefined` to `string | null`. In the PHP SDK the accessors for the newly required non-nullable members narrow from `?string` / `?int` to `string` / `int`, so passing null to a setter now raises a TypeError. The SDK is 0.x, so bump-minor-pre-major lands this as a minor bump.

### Bug Fixes

* **sdk:** correct the token example names and pin invalid_params in the 400 tests ([af6ed9d](https://github.com/studio-design/studio-auth/commit/af6ed9d3e984ee446ab366084e914e322dbf5e9d))
* **sdk:** declare the ProblemDetails members this API always returns ([a5bb57c](https://github.com/studio-design/studio-auth/commit/a5bb57c3f2961539b7321f865b5a822b55976be1))
* **sdk:** document only the 400 shape revoke and introspect can actually return ([e3fd7d5](https://github.com/studio-design/studio-auth/commit/e3fd7d53bc6d59c5a687476247210b3b5b0394ed))
* **sdk:** document the 400 responses six admin operations already return ([705caed](https://github.com/studio-design/studio-auth/commit/705caed4fdec6e50689c7a0df53a97dc8861b3b1)), closes [#1501](https://github.com/studio-design/studio-auth/issues/1501)
* **sdk:** document the problem+json shape the OAuth 400 responses also return ([d0f15bf](https://github.com/studio-design/studio-auth/commit/d0f15bf42612fae430fc3ae4bb34ac2734b9083b)), closes [#1502](https://github.com/studio-design/studio-auth/issues/1502)
* **sdk:** let the PHP SDK accept an explicitly-null required member ([8d253df](https://github.com/studio-design/studio-auth/commit/8d253df1f3987b58704cbca16ba2d7e202ca0b41)), closes [#1521](https://github.com/studio-design/studio-auth/issues/1521)
* **sdk:** 実装が返しているのに spec 未記載だった 400 レスポンスを記載する ([8a3cc3a](https://github.com/studio-design/studio-auth/commit/8a3cc3afe85a85b9e22af582e5101ed5f871bab7))

## [0.3.3](https://github.com/studio-design/studio-auth/compare/sdk-v0.3.2...sdk-v0.3.3) (2026-07-31)


### Features

* register post_logout_redirect_uris via the admin client API ([5d0c6b8](https://github.com/studio-design/studio-auth/commit/5d0c6b8dc6878754a2e7f9f627867841f34867d5))
* **sdk:** add post_logout_redirect_uris to admin client schemas ([0ce4ac7](https://github.com/studio-design/studio-auth/commit/0ce4ac7866d9da708ab4b11357a97518b5dedba2)), closes [#1464](https://github.com/studio-design/studio-auth/issues/1464)


### Bug Fixes

* **sdk:** pass primitive-only oneOf raw values through deserialization ([75a65ca](https://github.com/studio-design/studio-auth/commit/75a65ca54679dd9a78a4c61152699096a3aadbe2)), closes [#1520](https://github.com/studio-design/studio-auth/issues/1520)
* **sdk:** pass primitive-only oneOf raw values through SDK deserialization ([e62d29e](https://github.com/studio-design/studio-auth/commit/e62d29e818b9d6adce7683de4f924340567b256e))

## [0.3.2](https://github.com/studio-design/studio-auth/compare/sdk-v0.3.1...sdk-v0.3.2) (2026-07-22)


### Features

* **ci:** publish the auth API reference to studio-internal on stable SDK releases ([ca3e45c](https://github.com/studio-design/studio-auth/commit/ca3e45c720468a4f14036bebaaaeca35dff76fa3))
* **openapi:** add build:docs script for the static API reference bundle ([285c78d](https://github.com/studio-design/studio-auth/commit/285c78d8459d23d72179f01a9da9e52782d78d2d))


### Bug Fixes

* **sdk:** accept stdClass body and exact-match the problem+json media type ([862da81](https://github.com/studio-design/studio-auth/commit/862da81a90d6d5e93489d9c137f9845c8d453cb4))
* **sdk:** classify authorize/callback error formats per status ([5d561e5](https://github.com/studio-design/studio-auth/commit/5d561e55742ccfbf6b82469265458b581c75df95))
* **sdk:** correct auth examples and expand the SDK READMEs ([657f947](https://github.com/studio-design/studio-auth/commit/657f947c21c54298e1f69d69e6ec1796779fbcfc))
* **sdk:** correct auth examples and expand the SDK READMEs ([a1e9997](https://github.com/studio-design/studio-auth/commit/a1e9997b36f08d72d4354541317a894f51349fad))
* **sdk:** correct Node runtime guidance and error-shape docs ([4ebbc0f](https://github.com/studio-design/studio-auth/commit/4ebbc0fe25f3d5145ea2b5843876d018a6d676bd))
* **sdk:** gate getProblem() on the problem+json content type ([#1459](https://github.com/studio-design/studio-auth/issues/1459)) ([039e7d0](https://github.com/studio-design/studio-auth/commit/039e7d042267d7242556b9d1f27d84369518d0f0))
* **sdk:** gate getProblem() on the problem+json content type ([#1459](https://github.com/studio-design/studio-auth/issues/1459)) ([f2e467e](https://github.com/studio-design/studio-auth/commit/f2e467ee2fa980bbd6f6ffb151122ea29d4085bb))
* **sdk:** handle undefined response and deserialize-failure in error docs ([64a119b](https://github.com/studio-design/studio-auth/commit/64a119b55ed42c427dded20a583d5a922adc83d9))
* **sdk:** limit async ApiException conversion to transport exceptions ([8fcf53a](https://github.com/studio-design/studio-auth/commit/8fcf53a8a927186bc596a962c372ae4dc02ec558))
* **sdk:** make error-handling docs match actual SDK behavior ([a3e7bbc](https://github.com/studio-design/studio-auth/commit/a3e7bbce26ac5aef2770fc103807b3ae14646ff9))
* **sdk:** refer to the internal portal without exposing its hostname ([b7cd0d6](https://github.com/studio-design/studio-auth/commit/b7cd0d654a9ec31320049ca6a6eebd3ac1bfe576))
* **sdk:** reject async ConnectException as the base ApiException ([20192db](https://github.com/studio-design/studio-auth/commit/20192dba0d4b14dd196ce390137413618098e792))
* **sdk:** reject async ConnectException as the base ApiException ([3c25b51](https://github.com/studio-design/studio-auth/commit/3c25b51c94019b851391a04618b4030c5dbbe0dc))
* **sdk:** require a JSON object body before resolving Problem Details ([3bc478c](https://github.com/studio-design/studio-auth/commit/3bc478c7270407c2281dd136c19935388c58f8b2))
* **sdk:** scope OAuth error format to 400/401 in Node docs ([a4c596a](https://github.com/studio-design/studio-auth/commit/a4c596a1280a27fffaf574314a2c53b7d410103d))

## [0.3.1](https://github.com/studio-design/studio-auth/compare/sdk-v0.3.0...sdk-v0.3.1) (2026-06-15)


### Features

* **sdk:** document sso_enforced claim in IntrospectResponse ([4db12d8](https://github.com/studio-design/studio-auth/commit/4db12d8c0e48f43e10324a7f6c7ba606945a4ab1)), closes [#1312](https://github.com/studio-design/studio-auth/issues/1312)
* **sdk:** document the 403 user_disabled callback response ([50920f0](https://github.com/studio-design/studio-auth/commit/50920f043022d90e6b0a032257aa5aa6131b6fe8))
* **sdk:** expose 422 self-role-change-must-be-downgrade on member role PATCH ([d4ee967](https://github.com/studio-design/studio-auth/commit/d4ee9670789613b9f26ab57a61017e9b9effb299))
* **sdk:** expose given_name/family_name on OrganizationMemberUser ([8b445e2](https://github.com/studio-design/studio-auth/commit/8b445e2ec9654bb72aaae4f9d1b08e33823d67c0))
* user offboarding & SSO enforcement (epic [#1309](https://github.com/studio-design/studio-auth/issues/1309)) ([c8dd30a](https://github.com/studio-design/studio-auth/commit/c8dd30a85848c56966bd7a121146007f6331bd1d))

## [0.3.0](https://github.com/studio-design/studio-auth/compare/sdk-v0.2.26...sdk-v0.3.0) (2026-05-20)


### ⚠ BREAKING CHANGES

* **sdk:** PATCH /organizations/{organization_id}/members/{member_id} no longer returns 400 when the caller targets their own membership. Successful self-demotions now return 200, and attempts that would remove the last remaining owner return 409 (LastOwnerRoleCannotBeChanged) instead of 400. Clients that branched on the previous 400 contract must be updated to handle 200/409 accordingly.

### Features

* **sdk:** allow self-demotion on organization member role update ([ffbe6ab](https://github.com/studio-design/studio-auth/commit/ffbe6ab5dd5fefc7dd84d2c1625314ed928b5409))

## [0.2.26](https://github.com/studio-design/studio-auth/compare/sdk-v0.2.25...sdk-v0.2.26) (2026-05-16)


### Features

* **sdk:** auto-bind sole active organization on /oauth/authorize ([#1223](https://github.com/studio-design/studio-auth/issues/1223)) ([80be54a](https://github.com/studio-design/studio-auth/commit/80be54a67684a9067857d8619070f3aedaf3c1dd))

## [0.2.25](https://github.com/studio-design/studio-auth/compare/sdk-v0.2.24...sdk-v0.2.25) (2026-05-07)


### Features

* **sdk:** add domain/sso status fields to getMyOrganization ([a8e890d](https://github.com/studio-design/studio-auth/commit/a8e890db76dc29467af5c040426dfa571dcb16dc))
* **sdk:** extract inline enums to named component schemas ([8f261c2](https://github.com/studio-design/studio-auth/commit/8f261c2abfa02dac8ae14926aed39619047e8abb))
* **sdk:** extract Prompt enum to a named component schema ([5091bb6](https://github.com/studio-design/studio-auth/commit/5091bb6e3b74d8a3ef29c49e81b55f076d38a450))
* **sdk:** refine enum schemas after review, add drift tests ([e710be2](https://github.com/studio-design/studio-auth/commit/e710be28962966ff0d6cf00229f1f12e4f9ff1e0))


### Bug Fixes

* **sdk:** remove duplicate description in MyOrganization schema ([b77e8ef](https://github.com/studio-design/studio-auth/commit/b77e8efa0aa6b60d4f3b2b7be50693f2cd85c07b))

## [0.2.24](https://github.com/studio-design/studio-auth/compare/sdk-v0.2.23...sdk-v0.2.24) (2026-04-22)


### Features

* **sdk:** document user-scope 404 type URI for admin-portal-sessions ([4ec1a31](https://github.com/studio-design/studio-auth/commit/4ec1a31f67bc52c2f858ee354fcdaefe6a17d67c))
* **sdk:** document user-scope 404 type URI on invitations endpoint ([4f5b5b0](https://github.com/studio-design/studio-auth/commit/4f5b5b0e6bb9c6868b3f4934f3f1ed3f830cb3c2))


### Bug Fixes

* **openapi:** keep client authentication required for the token endpoint ([ae15201](https://github.com/studio-design/studio-auth/commit/ae152013e6a57e526053068c6dabae5d10959c56))
* **sdk:** restore JWK inheritance in generated PHP SDK ([bbebd87](https://github.com/studio-design/studio-auth/commit/bbebd87941aacc6c43542293d2ff5c0f260b6508))

## [0.2.23](https://github.com/studio-design/studio-auth/compare/sdk-v0.2.22...sdk-v0.2.23) (2026-04-21)


### Features

* **sdk:** add user-scope POST /organizations/{organization_id}/admin-portal-sessions ([130b13c](https://github.com/studio-design/studio-auth/commit/130b13c1d0dfd203dd085c3adc2d6032ae366adf))
* **sdk:** document 404 response on user-scope admin-portal-sessions and tighten auth description ([6f26a9d](https://github.com/studio-design/studio-auth/commit/6f26a9dd78f0c3546609ad1d1820a917ef78e38a))

## [0.2.22](https://github.com/studio-design/studio-auth/compare/sdk-v0.2.21...sdk-v0.2.22) (2026-04-21)


### Features

* **sdk:** add user-scope PATCH /organizations/{organization_id} spec ([4075aa5](https://github.com/studio-design/studio-auth/commit/4075aa501970cf36e406515f733f26555c3a619a))


### Bug Fixes

* **sdk:** resolve oneOf discriminator correctly in PHP SDK templates ([574e808](https://github.com/studio-design/studio-auth/commit/574e8082d7a56cb808b9b4b525064906abb3e5da))
* **sdk:** throw on unknown discriminator value instead of silently falling back ([10a8440](https://github.com/studio-design/studio-auth/commit/10a8440ffd7f4e0ac028be393675b016b4ddddba))

## [0.2.21](https://github.com/studio-design/studio-auth/compare/sdk-v0.2.20...sdk-v0.2.21) (2026-04-20)


### Features

* **sdk:** document error handling for getMyOrganization in TS SDK ([ffc71da](https://github.com/studio-design/studio-auth/commit/ffc71da1754dfdfff73cd1dae4cfb28419754845))
* **sdk:** document error handling for getMyOrganization in TS SDK ([a1b94fc](https://github.com/studio-design/studio-auth/commit/a1b94fce772698528f208aabd6fdde2f275d3a7f))

## [0.2.20](https://github.com/studio-design/studio-auth/compare/sdk-v0.2.19...sdk-v0.2.20) (2026-04-20)


### Bug Fixes

* **sdk:** remove hardcoded production URL from TS SDK README ([ee97c45](https://github.com/studio-design/studio-auth/commit/ee97c45362a26d88cb07e0057dffde53ea8cc5af))
* **sdk:** TS SDK READMEから本番URLを除去 & CHANGELOG同梱 ([3f26a7d](https://github.com/studio-design/studio-auth/commit/3f26a7d2bb5c862d2259511a214f33bfc19612b9))

## [0.2.19](https://github.com/studio-design/studio-auth/compare/sdk-v0.2.18...sdk-v0.2.19) (2026-04-20)


### Features

* **sdk-ts, sdk-php:** expose user-scope DELETE organization member endpoint ([e47ccf3](https://github.com/studio-design/studio-auth/commit/e47ccf331dae6153a95ec4eaeb31763e3b35c9d4))
* **sdk:** expose user-scope DELETE organization member endpoint ([ca003ea](https://github.com/studio-design/studio-auth/commit/ca003ea695db595f78ac8c9e3d691d9427ccd1bd))

## [0.2.18](https://github.com/studio-design/studio-auth/compare/sdk-ts-v0.2.17...sdk-ts-v0.2.18) (2026-04-20)


### Features

* **ci:** switch SDK publishing to tag-triggered OIDC workflow ([#1088](https://github.com/studio-design/studio-auth/issues/1088)) ([f5404d6](https://github.com/studio-design/studio-auth/commit/f5404d6dd8940462910a5493051063dc7d221ab3)), closes [#1077](https://github.com/studio-design/studio-auth/issues/1077)
* **sdk-ts, sdk-php:** expose user-scope DELETE organization member endpoint ([e47ccf3](https://github.com/studio-design/studio-auth/commit/e47ccf331dae6153a95ec4eaeb31763e3b35c9d4))
* **sdk:** replace Changesets with checksum-based auto-versioning ([6ab4bde](https://github.com/studio-design/studio-auth/commit/6ab4bde07009dab392da557f87f9b77583249e63))


### Bug Fixes

* **ci:** ヘルスチェックに IAM 認証トークンを付与 ([2395215](https://github.com/studio-design/studio-auth/commit/239521502f6dfc59496b3d0c26a90a9eb9043753))

## 0.2.5

### Patch Changes

- 2f4c850: chore(sdk-php): Packagist 公開に向けた SDK テンプレート・CI ワークフロー整備

## 0.2.4

### Patch Changes

- a44aeee: fix(sdk-php): PHP 8.4 互換性修正 — HeaderSelector の型エラーを解消

  `HeaderSelector::getNextWeight()` で `10 ** floor(...)` が `float` を返すため、
  PHP 8.4 の厳密な型チェックで `int` 戻り値型と不一致になる問題を修正。
  `adjustWeight()` のパラメータ型も `float` → `int` に統一。

## 0.2.3

### Patch Changes

- b8c0cbe: Fix PHP SDK version: remove hardcoded artifactVersion from config.json so CLI override works correctly

## 0.2.2

### Patch Changes

- d29fe0a: Initial PHP SDK release

## 0.2.1

### Patch Changes

- fddff51: Artifact Registry 移行に伴うリリースフロー確認

## 0.2.0

### Minor Changes

- d7c5ccb: Remove Workspace endpoints and models from the API

  The following Admin API endpoints have been removed:

  - `POST /admin/workspaces` (createWorkspace)
  - `GET /admin/workspaces` (listWorkspaces)
  - `GET /admin/workspaces/{workspace_id}` (getWorkspace)
  - `PATCH /admin/workspaces/{workspace_id}` (updateWorkspace)
  - `DELETE /admin/workspaces/{workspace_id}` (deactivateWorkspace)

  The following models have been removed:

  - `Workspace`
  - `AdminWorkspaceCreateRequest`
  - `AdminWorkspaceCreatedResponse`
  - `AdminWorkspaceListResponse`
  - `AdminWorkspaceUpdateRequest`

  Workspace management will be handled by client-side APIs instead of the shared auth server.

## 0.1.0

### Minor Changes

- 3e0166b: Initial release of TypeScript SDK for Auth Service API

  - Auto-generated TypeScript types and SDK functions from OpenAPI spec
  - Fetch-based HTTP client with authentication support
  - All API operations available as tree-shakeable functions
