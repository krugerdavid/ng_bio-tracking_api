# Roles y permisos

Tres niveles de acceso: **root**, **admin** y **member**. Autorización con políticas de Laravel (DRY) y `Gate::before` para root.

## Roles

| Rol     | Descripción |
|--------|-------------|
| **root**  | Acceso total. Puede crear/editar/eliminar usuarios (admin o member). |
| **admin** | Crear y gestionar usuarios (admin o member), miembros, pagos, bioimpedancia, planes. Ver audit log. |
| **member** | Acceso a **sus** datos: su ficha de miembro, sus pagos, su bioimpedancia, su plan. Puede cargar fecha de nacimiento y género. No ve otros miembros ni audit log. |

## Relación User ↔ Member

- **members.user_id** (nullable): cuando un usuario tiene rol `member`, puede estar vinculado a un único `Member` (su ficha).
- **User** tiene `member()` (hasOne) y **Member** tiene `user()` (belongsTo).
- **Invite:** `POST /api/members/{id}/invite` crea/vincula el User y envía el mail. Ver [MEMBER_INVITE.md](MEMBER_INVITE.md).
- El endpoint `GET /api/me` devuelve `member_id` cuando el usuario tiene rol member y está vinculado a un miembro.

## Crear usuarios (root / admin según UserPolicy)

- **POST /api/users**: crear usuario con `role: admin` o `role: member`. No se puede asignar `root` por API.
- Preferir **invite** para miembros atletas (vincula ficha + mail), no solo `POST /users`.

## Acceso member

El rol **member** puede **ver** su ficha, bioimpedancia, pagos, plan y deuda, y **actualizar** fecha de nacimiento y género de su propia ficha. No puede crear/editar/eliminar el resto de esos recursos ni invitar.

## Cómo está implementado (DRY)

1. **Enum** `App\Enums\Role`: valores `root`, `admin`, `member` y `assignableValues()` para validación.
2. **User**: `role` casteado a `Role`, helpers `isRoot()`, `isAdmin()`, `isMember()`, `canAccessAllMembers()`, relación `member()`.
3. **Policies** por modelo (User, Member, Bioimpedance, Payment, MembershipPlan, AuditLog): una política por recurso, descubiertas por convención.
4. **AuthServiceProvider**: `Gate::before` para que root tenga siempre `true` en cualquier capacidad.
5. **Repositorios**: `MemberRepository::searchForUser(User $user, ...)` devuelve todos los miembros para admin/root o solo el del usuario para member.
6. **Controladores**: `$this->authorize('action', $model)` en cada método; para listados por `memberId` se autoriza `view` sobre el `Member` correspondiente.

## Asignar rol a un usuario existente

Por seeder o tinker:

```php
$user = User::find(1);
$user->update(['role' => 'admin']);
```

Para vincular un usuario member a un miembro:

```php
$member = Member::find($memberUuid);
$member->update(['user_id' => $user->id]);
```

## Tests

- Los tests que requieren listar o crear miembros usan `User::factory()->admin()->create()`.
- La factory por defecto crea usuarios con `role: member`.
