# API Description

The forum authentication info service exposes OpenRA forum profile metadata for a player fingerprint.

It is used to resolve a player’s authentication fingerprint into forum-related profile information, including public key status, forum profile identity, avatar metadata, rank, and badges.

## Endpoint

Base URL would be https://forum.openra.net

### Get player forum authentication info

```http
GET /openra/info/{fingerprint}
```

## Path Parameters

| Name | Type | Required | Description |
|---|---:|:---:|---|
| `fingerprint` | string | Yes | Player fingerprint UUID used to look up the associated forum authentication profile. |

## Response Format

The service returns a MiniYAML (YAML with tabs instead of spaces) document.

The top-level response contains a `Player` object.

```MiniYaml
Player:
	Fingerprint: string
	PublicKey: string
	KeyRevoked: boolean
	ProfileID: integer
	ProfileName: string
	ProfileRank: string
	Joined: string
	Avatar:
		Src: string
		Width: integer
		Height: integer
	Badges:
		Badge:
			Label: string
			Icon24: string
			Icon48: string
			Icon72: string
```

## Response Fields

### `Player`

| Field | Type | Description |
|---|---:|---|
| `Fingerprint` | string | The player fingerprint that was looked up. |
| `PublicKey` | string | The public key associated with the player identity. |
| `KeyRevoked` | boolean | Indicates whether the associated public key has been revoked. |
| `ProfileID` | integer | Numeric phpBB forum profile/user ID. See `https://oraladder.net/player/{id}` or `https://forum.openra.net/memberlist.php?mode=viewprofile&u={id}` |
| `ProfileName` | string | Forum username associated with the fingerprint. |
| `Joined` | string | SQL or ISO-like datetime: `YYYY-MM-DD HH:mm:ss` |
| `ProfileRank` | string | Forum rank or title for the user. |
| `Avatar` | object | Avatar image metadata. |
| `Badges` | object | Badge metadata associated with the forum profile. |

### `Avatar`

| Field | Type | Description |
|---|---:|---|
| `Src` | string | Avatar image URL or path. |
| `Width` | integer | Avatar image width. |
| `Height` | string | Avatar image height. |

### `Badges`

| Field | Type | Description |
|---|---:|---|
| `Badge` | object | A badge assigned to the profile. |

### `Badge`

| Field | Type | Description |
|---|---:|---|
| `Label` | string | Human-readable badge name. |
| `Icon24` | string | URL or path to a 24px badge icon. |
| `Icon48` | string | URL or path to a 48px badge icon. |
| `Icon72` | string | URL or path to a 72px badge icon. |