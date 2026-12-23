/**
 * @file: docs/testing.md
 * @description: Тесты public alpha
 * @created: 2026-08-09
 */

# Testing

## Unit / Jest (mobile)

```bash
npm run test
# или:
cd apps/mobile && npx jest
```

Тесты, зависящие от отсутствующего `test-utils` mock-слоя, удалены из public alpha.
Stale suites `stores/__tests__/mindset.test.ts` и `players.test.ts` временно исключены из default Jest (`testPathIgnorePatterns`) — ColorSystem/focus fixtures устарели; запускать явно при починке.

## Backend pytest

```bash
# в активированном venv, из корня репозитория
py -3.11 -m pytest src/backend/tests -q
```

Если каталог tests отсутствует в вашей копии — достаточно Jest + Maestro smoke для alpha-проверки UI.

## Maestro smoke (Android emulator)

Требования: установленный [Maestro](https://maestro.mobile.dev/), running emulator, local API (`npm run docker:up`).

```bash
npm run e2e:smoke
# или полный pack:
npm run e2e
```

Windows helper: `scripts/maestro-test.ps1`.

## Что не входит в стандартный локальный прогон по умолчанию

- field-debug ZIP / bugreport с USB-устройств;
- device-specific packs на личных телефонах;
- зависимость от private remote API.
