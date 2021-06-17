## 1. Blocs & Cubits
Since Cubits are a subset of Blocs, we’ll see how Blocs are implemented in the project since every Cubit could be turned into a Bloc but a Bloc could not necessarily be turned into a Cubit.

Blocs are composed of 3 elements:
### a. Bloc events
Blocs Events are what the UI will send to the Bloc.  
A Bloc can have a multitude of events.
```dart
abstract class UserEvent{
  const UserEvent();
}

class GetUser extends UserEvent {
  final String id;
  const GetUser(this.id);
}
```
### b. Bloc states
Bloc States are what the Bloc will send to the UI.  
They represent each possible states of the Bloc.  
In the example below, **UserStatus** is an _enum_ which contains a field for each state.  
```dart
class UserState {
  final User user;
  final UserStatus status;

  const UserState._({this.user, this.status = UserStatus.Initial});

  const UserState.initial() : this._();
  
  const UserState.loading(): this._(status: UserStatus.Loading);

  const UserState.success(User user): this._(user: user, status: UserStatus.Success);
}
```
### c. Bloc

The Bloc class is where the magic happens.  
It extends both the Event and State classes.  
The function **mapEventToState** is where the events received from the UI will be treated and the Bloc will yield its states.

Inside the Bloc class, the Bloc can hold a repository if he needs one and can even have others Blocs since Blocs are also able to listen to each other via _StreamSubscription_ so they can react when their states change.
```dart
class UserBloc extends Bloc<UserEvent, UserState> {
  final UsersRepository _usersRepository;
  final AuthenticationBloc _authbloc;
  StreamSubscribtion _authSubscription;

  UserBloc({@required UsersRepository usersRepository,
    @required AuthenticationBloc authBloc}) : _usersRepository =
    usersRepository, _authBloc = authBloc, super(UserState.initial()) {
    _authSubscription = _authBloc.listen((state) {
      if (state.status == AuthenticationStatus.Authenticated) {
        add(GetUser(state.user.id));
      }
    });
  }
  
  @override
  Stream<UserState> mapEventToState(UserEvent event) async* {
    yield UserState.loading();
    if (state is AddUser) {
      yield* _mapAddToState(event.user);
    }
    .........
  }
  
  Stream<UserState> _mapAddToState(User user) async* {
    try {
      await _usersRepository.addUser(user);
      yield UserState.success(user);
    } on Exception {
      yield UserState.error();
    }
  }
  .........
}
```
It is in the **mapEventToState** the Bloc will communicate with the repository and then the repository can use its provider to make API calls.

## 2. Linking to the UI
The UI can communicate with Blocs easily thanks to the [flutter_bloc](https://pub.dev/packages/flutter_bloc) package.

When a user interacts with the application, for example when he presses a button, which implies a state change, your UI can send an _Event_ to the Bloc.
```dart
BlocProvider.of<AnimeCubit>(context).getTopAnimes();
```
The fact that you have complete control on where you will listen or build your Bloc is what makes it possible to rebuild only specific Widgets when the state changes instead of the entire Widget Tree.  

One of the advantages of Bloc is that it makes it easier to let the user know what is going one behind the scenes of the application, if the data is loading or if an error occurred.
```dart
Widget _buildAnimesList() {
  return BlocBuilder<AnimesCubit, AnimesState>(
    builder: (context, state) {
      if (state us AnimesLoading) {
        return CircularProgressIndicator(
          backgroundColor: Colors.white,
          valueColor: Theme.of(context).primaryColor,
        );
      } else if (state is RecipesError) {
        return Text('No result found');
      }
    }
  );
}
```
