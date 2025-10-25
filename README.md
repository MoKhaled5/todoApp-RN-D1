# TODO APP - React Native with Expo

A simple and elegant todo application built with React Native and Expo.

## Features

- ✅ **Header** with "TODO APP" title
- ✅ **Two input fields** for todo title and description
- ✅ **Submit button** to add new todos
- ✅ **Filter tabs** to switch between All, Completed, and Pending todos
- ✅ **FlatList** to display all todos efficiently
- ✅ **Mark as complete** by tapping on a todo item
- ✅ **Delete todos** with the delete button
- ✅ **Clean and organized** UI with modern styling

## Getting Started

### Prerequisites

- Node.js installed on your machine
- Expo Go app installed on your mobile device (optional, for mobile testing)

### Installation

The project is already set up and ready to run!

### Running the App

1. Navigate to the project directory:
```bash
cd todo-app
```

2. Start the Expo development server:
```bash
npm start
```

3. Choose one of the following options:
   - **Web**: Press `w` to open in web browser
   - **Android**: Press `a` to run on Android emulator (requires Android Studio)
   - **iOS**: Press `i` to run on iOS simulator (requires macOS and Xcode)
   - **Mobile Device**: Scan the QR code with Expo Go app

### Alternative Commands

```bash
npm run web      # Run on web browser
npm run android  # Run on Android
npm run ios      # Run on iOS (macOS only)
```

## How to Use

1. **Add a Todo**:
   - Enter a title in the "Todo Title" field
   - Optionally, add a description in the "Todo Description" field
   - Click the "Submit" button

2. **Mark as Complete**:
   - Tap on any todo item to toggle its completion status
   - Completed todos will have a checked checkbox and strikethrough text

3. **Filter Todos**:
   - Use the filter tabs to view:
     - **All**: Shows all todos
     - **Completed**: Shows only completed todos
     - **Pending**: Shows only pending (uncompleted) todos

4. **Delete a Todo**:
   - Click the red "×" button on the right side of any todo item

## Project Structure

```
todo-app/
├── App.js          # Main application file with all functionality
├── package.json    # Project dependencies
├── app.json        # Expo configuration
└── assets/         # Images and other assets
```

## Technologies Used

- **React Native** - Mobile app framework
- **Expo** - Development platform
- **React Hooks** - State management (useState)
- **FlatList** - Efficient list rendering
- **SafeAreaView** - Safe rendering on all devices

## Code Structure

The app is organized into clean, reusable sections:

- **State Management**: Uses React Hooks (useState) for managing todos, filters, and input values
- **Component Functions**: 
  - `addTodo()` - Adds new todo to the list
  - `toggleTodo()` - Marks todo as complete/incomplete
  - `deleteTodo()` - Removes todo from the list
  - `getFilteredTodos()` - Returns filtered todos based on selected tab
  - `renderTodo()` - Renders individual todo items
- **UI Components**: Header, Input Section, Filter Tabs, and Todo List

## Styling

The app uses a clean, modern design with:
- Green color scheme (#4CAF50)
- Rounded corners and shadows for depth
- Responsive layout that works on all screen sizes
- Clear visual feedback for user interactions

---

**Developed with ❤️ using React Native and Expo**
