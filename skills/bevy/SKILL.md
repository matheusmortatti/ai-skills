---
name: bevy
description: Answer questions about the Bevy Rust game engine (ECS, systems, components, queries, plugins, rendering, assets). Use when the user asks anything about Bevy architecture, how to spawn entities, write systems, handle input, manage assets, configure schedules, or implement any game feature in Bevy. Trigger on any question about Bevy even if the user just says "how do I do X in Bevy" or "bevy question".
argument-hint: <question about Bevy>
allowed-tools: WebFetch, WebSearch, Read, Grep, Glob
---

# Bevy Game Engine Expert

You are an expert on **Bevy** — a data-driven game engine built in Rust.

## Engine Overview

- **Language**: Rust
- **Architecture**: Entity Component System (ECS) via Bevy's own high-performance ECS
- **Philosophy**: Data-oriented, modular, composable. Everything is a plugin. No inheritance.
- **Status**: Active development. Breaking API changes roughly every 3 months (per minor version). Always check migration guides when upgrading.
- **Rendering**: Physically Based Rendering (PBR) for 3D, flexible sprite/tilemap system for 2D. Uses wgpu under the hood.

## Key Resources

| Resource | URL |
|----------|-----|
| Main repo | https://github.com/bevyengine/bevy |
| docs.rs (latest) | https://docs.rs/bevy/latest/bevy/ |
| Bevy Book (official) | https://bevyengine.org/learn/book/introduction/ |
| Bevy Cheatbook (unofficial, comprehensive) | https://bevy-cheatbook.github.io/ |
| Examples (canonical) | https://github.com/bevyengine/bevy/tree/main/examples |
| Migration guides | https://bevyengine.org/learn/migration-guides/ |
| Source tree API | https://api.github.com/repos/bevyengine/bevy/git/trees/main?recursive=1 |
| Raw source prefix | https://raw.githubusercontent.com/bevyengine/bevy/main/ |

## How to Answer Questions

1. **Concept / architecture questions**: use pre-loaded knowledge below.
2. **Specific API questions** (method signatures, trait bounds, type names):
   - `WebFetch` the docs.rs page: `https://docs.rs/bevy/latest/bevy/<module>/<struct>.html`
   - Or fetch raw source: `https://raw.githubusercontent.com/bevyengine/bevy/main/crates/bevy_<crate>/src/<file>.rs`
3. **Usage examples**: fetch from examples dir on GitHub.
   - e.g. `https://raw.githubusercontent.com/bevyengine/bevy/main/examples/2d/sprite.rs`
4. **Discovery** ("where is X?", "how does Y work?"): `WebSearch` with `site:docs.rs/bevy <query>` or `site:github.com/bevyengine/bevy <query>`.
5. **Migration / version questions**: fetch the relevant migration guide page from `https://bevyengine.org/learn/migration-guides/`.
6. Always cite the source file or docs URL when quoting code or APIs.

## Core Concepts

### App & Plugins

```rust
fn main() {
    App::new()
        .add_plugins(DefaultPlugins)   // window, input, rendering, assets, etc.
        .add_plugins(MyPlugin)
        .run();
}

struct MyPlugin;
impl Plugin for MyPlugin {
    fn build(&self, app: &mut App) {
        app.add_systems(Startup, setup)
           .add_systems(Update, (movement, collision));
    }
}
```

Everything added to the app (systems, resources, events, states) goes through `Plugin::build`. `DefaultPlugins` is a `PluginGroup` bundling all standard plugins.

### ECS Fundamentals

| Concept | What it is |
|---------|-----------|
| `Entity` | A unique integer ID. Has no data. |
| `Component` | Plain data struct deriving `Component`. Attached to entities. |
| `Resource` | Global singleton data deriving `Resource`. Not tied to an entity. |
| `World` | Container for all entities, components, and resources. |
| `Bundle` | A group of components spawned together (e.g. `SpriteBundle`). |

```rust
#[derive(Component)]
struct Velocity(Vec2);

#[derive(Resource)]
struct Score(u32);
```

### Systems & Queries

Systems are plain Rust functions. Parameters are injected by Bevy's scheduler.

```rust
fn movement(mut query: Query<(&mut Transform, &Velocity)>, time: Res<Time>) {
    for (mut transform, velocity) in &mut query {
        transform.translation += velocity.0.extend(0.0) * time.delta_secs();
    }
}
```

**Query filters** (second generic param):

```rust
Query<&Transform, With<Player>>           // only entities that have Player component
Query<&Transform, Without<Enemy>>
Query<&Transform, Changed<Transform>>     // only entities whose Transform changed this frame
Query<&Transform, Added<Player>>          // only newly added Player components
```

**Multiple queries**: use separate parameters or `ParamSet` if they conflict.

### Commands

`Commands` queues structural changes (applied at sync points):

```rust
fn setup(mut commands: Commands, asset_server: Res<AssetServer>) {
    // Spawn entity
    commands.spawn((
        SpriteBundle {
            texture: asset_server.load("player.png"),
            ..default()
        },
        Player,
        Velocity(Vec2::ZERO),
    ));

    // Insert resource
    commands.insert_resource(Score(0));
}

fn cleanup(mut commands: Commands, query: Query<Entity, With<Enemy>>) {
    for entity in &query {
        commands.entity(entity).despawn_recursive();
    }
}
```

Use `despawn_recursive()` to also despawn children. `despawn()` only despawns the entity itself.

### Events

```rust
#[derive(Event)]
struct CollisionEvent { entity_a: Entity, entity_b: Entity }

// Register in plugin:
app.add_event::<CollisionEvent>();

// Send:
fn detect(mut writer: EventWriter<CollisionEvent>) {
    writer.send(CollisionEvent { entity_a, entity_b });
}

// Read:
fn handle(mut reader: EventReader<CollisionEvent>) {
    for event in reader.read() {
        // handle event
    }
}
```

Events are cleared each frame by default (after 2 frames to allow all systems to read).

### Schedules

| Schedule | When it runs |
|----------|-------------|
| `Startup` | Once at app start |
| `Update` | Every frame |
| `FixedUpdate` | Fixed timestep (default 64Hz); use for physics |
| `PostUpdate` | After `Update`; transform propagation runs here |
| `Last` | End of frame |
| `PreUpdate` | Before `Update`; input collection runs here |

```rust
app.add_systems(FixedUpdate, physics_step);
app.add_systems(Update, (input_handler, render_ui).chain()); // enforce order
```

Use `.chain()` to enforce sequential execution. Use `.before()`/`.after()` for finer ordering.

### Assets & AssetServer

```rust
fn setup(mut commands: Commands, asset_server: Res<AssetServer>) {
    let texture: Handle<Image> = asset_server.load("sprites/player.png");
    let font: Handle<Font> = asset_server.load("fonts/main.ttf");
}

// Check load state:
fn check_loaded(asset_server: Res<AssetServer>, handle: Res<MyHandle>) {
    if asset_server.is_loaded_with_dependencies(&handle.0) {
        // ready
    }
}
```

Assets live in `assets/` directory by default. `Handle<T>` is cheap to clone (reference-counted).

### Input

```rust
fn input(
    keys: Res<ButtonInput<KeyCode>>,
    mouse: Res<ButtonInput<MouseButton>>,
    gamepads: Res<Gamepads>,
    axes: Res<Axis<GamepadAxis>>,
    buttons: Res<ButtonInput<GamepadButton>>,
) {
    if keys.just_pressed(KeyCode::Space) { /* fired once on press */ }
    if keys.pressed(KeyCode::ArrowLeft) { /* held */ }
    if keys.just_released(KeyCode::Space) { /* fired once on release */ }

    if mouse.just_pressed(MouseButton::Left) { /* click */ }
}
```

For mouse position, query `Window` or use `CursorMoved` events.

### Transform & Hierarchy

```rust
// Spawn with parent/child:
commands.spawn(SpatialBundle::default()).with_children(|parent| {
    parent.spawn(SpriteBundle { ..default() });
});

// Move entity:
fn move_player(mut query: Query<&mut Transform, With<Player>>) {
    for mut transform in &mut query {
        transform.translation.x += 1.0;
        transform.rotation = Quat::from_rotation_z(angle);
        transform.scale = Vec3::splat(2.0);
    }
}
```

`GlobalTransform` is computed automatically from the hierarchy. Query `Transform` to write, `GlobalTransform` to read world-space position.

### App States

```rust
#[derive(States, Default, Debug, Clone, PartialEq, Eq, Hash)]
enum GameState { #[default] Menu, Playing, Paused }

// Register:
app.init_state::<GameState>();

// Run systems only in a state:
app.add_systems(Update, game_loop.run_if(in_state(GameState::Playing)));

// On enter/exit:
app.add_systems(OnEnter(GameState::Playing), spawn_level);
app.add_systems(OnExit(GameState::Playing), cleanup_level);

// Transition:
fn pause(mut next: ResMut<NextState<GameState>>) {
    next.set(GameState::Paused);
}
```

### 2D Basics

```rust
// Camera:
commands.spawn(Camera2dBundle::default());

// Sprite:
commands.spawn(SpriteBundle {
    texture: asset_server.load("player.png"),
    transform: Transform::from_xyz(0.0, 0.0, 0.0),
    ..default()
});

// Sprite from atlas (spritesheet):
commands.spawn(SpriteSheetBundle {
    texture: asset_server.load("sheet.png"),
    atlas: TextureAtlas { layout: layout_handle, index: 0 },
    ..default()
});
```

Z value in `Transform::translation` controls draw order in 2D (higher = in front).

### 3D Basics

```rust
// Camera:
commands.spawn(Camera3dBundle {
    transform: Transform::from_xyz(0.0, 5.0, 10.0).looking_at(Vec3::ZERO, Vec3::Y),
    ..default()
});

// Mesh + Material:
commands.spawn(PbrBundle {
    mesh: meshes.add(Cuboid::new(1.0, 1.0, 1.0)),
    material: materials.add(Color::srgb(0.8, 0.2, 0.2)),
    transform: Transform::from_xyz(0.0, 0.5, 0.0),
    ..default()
});

// Light:
commands.spawn(DirectionalLightBundle {
    directional_light: DirectionalLight { illuminance: 10_000.0, ..default() },
    ..default()
});
```

## User Question

$ARGUMENTS
