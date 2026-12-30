# reactive_links_picker

A reusable **Flutter** package that provides a custom `reactive_forms` control for adding, editing, and drag-and-drop reordering dynamic social media and web links inside Flutter forms.

---

## Overview (For Non-Technical Reviewers)

Apps like digital business cards, user profiles, and link-in-bio tools let users attach multiple social links (LinkedIn, GitHub, Facebook, websites) and rearrange their order. Instead of rebuilding that UI and form validation from scratch in every app, `reactive_links_picker` packages it as a drop-in, reusable Flutter component.

---

## Key Features

- **Native `reactive_forms` Integration:** Works seamlessly with `FormGroup`, validation rules, and reactive form state.
- **Drag-and-Drop Reordering:** Powered by `flutter_reorderable_list` for smooth link ordering.
- **Typed Immutable Models:** Built with `freezed` and `json_serializable` for safe serialization and predictable state.
- **Social Icon Support:** Uses `font_awesome_flutter` and clean dashed-border add targets (`dotted_border`).

---

## Tech Stack

- **Dart / Flutter:** SDK `>=3.0.5 <4.0.0`, Flutter `>=1.17.0`
- **Dependencies:** `reactive_forms`, `flutter_reorderable_list`, `freezed_annotation`, `json_annotation`, `font_awesome_flutter`, `dotted_border`
- **Tooling:** `build_runner`, `freezed`, `json_serializable`, `flutter_test`, `flutter_lints`

---

## Getting Started

Add the package to your `pubspec.yaml`:

```yaml
dependencies:
  reactive_links_picker:
    git:
      url: https://github.com/Dionnie/reactive_links_picker.git
```

Then run:
```bash
flutter pub get
```

See the [`example/`](./example) directory for a runnable sample app demonstrating form binding and reordering.

---

## Development & Testing

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter test
```
