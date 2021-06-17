## Advantages
Concerning the data layer, we chose to handle the backend in repositories.

The advantages of doing so are:
- Packages imports are in the repository in which they are used only. This prevents us from having a pubsec.yml with a lot of imports necessary to only a particular feature.
- The backend is completely independent from the rest of the application.
- Code can be easily reused in another project.

## Models
It is a blueprint of the data the application will work with.
```dart
class User extends Equatable {
  final String id;
  final String name;
  final String email;
  final String photo;

  const User(this.id, this.name, this.email, this.photo);

  List<Object> get props => [this.id, this.email, this.name, this.photo, this.bio];
}
```

## Providers
The Provider is like an API for your own application which serves as a direct communication to the data sources. Its responsibility is to make API calls and handle the raw data.

Each repository has an abstract class AProvider that every Provider will extend from.  
The goal here is to define each function that will need to be implemented for every provider.
```dart
abstract class AProvider {
  /// Returns the [User] based on the provided id.
  /// Throws a [GetUserFailure] if an exception occurs.
  Future<User> getUser(String id);
  /// Creates a new user with the provided [User].
  /// Throws a [AddUserFailure] if an exception occurs.
  Future<void> addUser(User user);
}
```
Then every provider has a dedicated class based on what we use for the backend.  
They will implement the AProvider functions and make the appropriate API calls.

```dart
class FirestoreProvider extends AProvider {
  final usersCollection = FirebaseFirestore.instance.collection('users');
  
  @override
  Future<void> addUser(User user) async {
    try {
      return usersCollection.doc(user.id).set(user.toDocument());
    } on Exception {
      throw AddUserFailure();
    }
  }
}
```
## Repositories

The repository is a wrapper around 1 or more data providers.  
It’s the part of the data layer Blocs communicate with.  
It’s also the place for fine-tuning the data before giving it as a response to the Bloc.  
```dart
class UsersRepository {
  FirestoreProvider _provider = FirestoreProvider();

  Future<User> getUser(String id) async => await _provider.getUser(id);
}
```
Ideally, we would like for the Repository class to be templated as such:
```dart
class UsersRepository extends <T extends AProvider> {
  T _provider = T();
}
```
And provide the Provider you need when you instantiate the repository to have a complete abstraction.

Unfortunately, Dart does not support instantiating from a generic type parameter yet.  
If and when they add this feature, we will be able to support it in our code.