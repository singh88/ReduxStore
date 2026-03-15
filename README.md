# ReduxSwift

[Medium Blog](https://manishsingh-85983.medium.com/redux-swift-part-1-183262257d0d)

This repository implements the Redux architecture in Swift, enabling RxSwift and Combine-based applications to leverage unidirectional data flow.

### Why Redux?
Redux promotes a single source of truth for state management, helping to prevent floating variables and excessive boolean flags in various view models and view controllers.

### Components
* State
* Action
* ActionHandler
* Reducer

#### State
The state is where all computations for state mutation occur. The `State` type encapsulates all feature-specific and app-wide state values.

#### Action
An action encapsulates all the events that can happen in the feature or app. For instance, a screen can have a button and a label, and a button tap event qualifies as an action.

```
enum Action {
    case buttonTap
}
```

#### ActionHandler
The `ActionHandler` encapsulates the implementation details of the `Action` type. This handles all asynchronous calls for your features.

#### Reducer
The Reducer plays a pivotal role in updating the state and triggering any side effects that follow a state mutation. It is accessible via the store and exclusively manages the state's evolution. The store informs listeners of state changes and side effect alterations, while side effects influence shifts in the overall user experience.

#### Side Effects
Side effects are outcomes or effects resulting from various actions, triggered by user interactions, asynchronous calls, or other events. Unlike a simple action that represents an intent or state change, side effects refer to broader consequences often extending beyond the immediate scope of an action.

### Quick Start
1. Clone the repository:
   ```bash
   git clone https://github.com/singh88/ReduxStore.git
   ```
2. Navigate to the project directory.
3. Install dependencies.
4. Run the project.

### Testing
Run tests using the following command:
```bash
npm test
```

### Contributions
We’re open to contributions! Fork the repository and create a pull request documenting your changes and why they are necessary.

### License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.