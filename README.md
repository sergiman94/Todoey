# Todoey

A colorful, category-based to-do list app for iOS built with Swift. Todoey lets you organize tasks into categories, each with its own unique color theme. Items can be added, checked off, searched, and deleted with swipe gestures.

## Features

- **Category Management** -- Create categories to group related tasks. Each category is automatically assigned a random color.
- **Task Management** -- Add to-do items within any category. Tap an item to toggle its completion status.
- **Swipe to Delete** -- Swipe right-to-left on any category or item to delete it.
- **Search** -- Filter items within a category using the built-in search bar.
- **Color Gradients** -- Items within a category are displayed with a gradient effect that darkens progressively, with automatic contrast-adjusted text colors for readability.
- **Persistent Storage** -- All data is persisted locally using Realm Database.

## Tech Stack

| Component        | Technology                                         |
|------------------|----------------------------------------------------|
| Language         | Swift 4                                            |
| Platform         | iOS 11.1+                                          |
| UI Framework     | UIKit (Storyboards)                                |
| Database         | [Realm Swift](https://realm.io/docs/swift/latest/) |
| UI Libraries     | [ChameleonFramework](https://github.com/viccalexander/Chameleon) (flat colors and gradients), [SwipeCellKit](https://github.com/SwipeCellKit/SwipeCellKit) (swipeable table view cells) |
| Architecture     | MVC                                                |

## Requirements

- Xcode 9.0 or later
- iOS 11.1+ deployment target
- CocoaPods (or manually installed dependencies)

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd Todoey
   ```

2. **Install dependencies:**
   The project depends on three third-party frameworks managed via CocoaPods. If a `Podfile` is not present, create one with the following contents:
   ```ruby
   platform :ios, '11.1'

   target 'Todoey' do
     use_frameworks!

     pod 'RealmSwift'
     pod 'ChameleonFramework/Swift', :git => 'https://github.com/viccalexander/Chameleon.git'
     pod 'SwipeCellKit'
   end
   ```
   Then run:
   ```bash
   pod install
   ```

3. **Open the workspace:**
   ```bash
   open Todoey.xcworkspace
   ```
   > **Note:** After installing pods, always open the `.xcworkspace` file, not the `.xcodeproj`.

4. **Build and run** the project on the iOS Simulator or a physical device (Cmd + R in Xcode).

## Project Structure

```
Todoey/
├── AppDelegate.swift                  # App entry point; initializes Realm
├── Controllers/
│   ├── CategoryViewController.swift   # Displays and manages task categories
│   ├── TodoListViewController.swift   # Displays and manages items within a category
│   └── SwipeTableViewController.swift # Base class providing swipe-to-delete functionality
├── DataModel/
│   ├── Category.swift                 # Realm model for categories (name, colour, items)
│   ├── Item.swift                     # Realm model for to-do items (title, done, dateCreated)
│   └── DataModel.xcdatamodeld/        # Core Data model (legacy, not actively used)
├── View/
│   └── Base.lproj/
│       ├── Main.storyboard            # Main UI layout
│       └── LaunchScreen.storyboard    # Launch screen
├── Assets.xcassets/                   # App icons and image assets (Trash icon)
└── Info.plist                         # App configuration
```

## Data Model

The app uses Realm with two related models:

- **Category** -- Has a `name` (String), `colour` (hex String), and a one-to-many relationship to `Item` objects.
- **Item** -- Has a `title` (String), `done` (Bool), `dateCreated` (Date), and an inverse link back to its parent `Category`.

## How It Works

1. Launch the app to see the **Categories** screen.
2. Tap the **+** button to create a new category (a random color is assigned automatically).
3. Tap a category to navigate to its **Items** list, which adopts the category's color as a gradient theme.
4. Tap **+** to add a new to-do item within that category.
5. Tap an item to toggle its checkmark (done/not done).
6. Use the **search bar** to filter items by title.
7. Swipe left on any category or item to reveal the **delete** action.

## License

This project was created by Sergio Manrique (Clever.Inc) in 2018.
