![Room with ViewModel](https://codelabs.developers.google.com/codelabs/android-room-with-a-view/img/3840395bfb3980b8.png)

The above image comes from [codelabs](https://codelabs.developers.google.com/codelabs/android-room-with-a-view/) and is part of a tutorial I followed to implement the Room Persistence Library with a ViewModel.

***

# Why use Room?
From the [Android Docs on Room](https://developer.android.com/topic/libraries/architecture/room.html):
> The Room persistence library provides an abstraction layer over SQLite to allow fluent database access while harnessing the full power of SQLite.

This abstraction releases us from having to manually write SQL queries. Instead, we access Room Entities as if they were POJOs and let Room handle the rest. (You may need to provide [converters](https://developer.android.com/training/data-storage/room/referencing-data.html) for more complex data types so that Room knows how to store and read that data).

# Entities
The MPG Tracker app has the following entities:

**Vehicle** - A user's vehicle. Contains identifying information about the vehicle.\
**Trip** - Fuel trips made by a vehicle.\
**Expense** - Non-fuel expenses for a vehicle.

Each entity looks like a POJO with the exception of a few added annotations. For example, here is the Vehicle Entity:
```
@Entity(tableName="vehicles")
public class Vehicle {

    @PrimaryKey(autoGenerate=true)
    public int id;

    public String name;
    public String year;
    public String make;
    public String model;
    public String description;
    public String licensePlate;
    public String vin;
    public String insurancePolicy;
    public boolean active;

    public Vehicle(String name, String year, String make, String model, String description, String licensePlate, String vin, String insurancePolicy, boolean active) {
        this.name = name;
        this.year = year;
        this.make = make;
        this.model = model;
        this.description = description;
        this.licensePlate = licensePlate;
        this.vin = vin;
        this.insurancePolicy = insurancePolicy;
        this.active = active;
    }
}
```


# DAOs
Per the diagram above, these entities each have their own Data Access Object (DAO). The DAOs allow us to easily specify methods to access our SQLite tables. As an example, here is the Vehicle DAO:
```
@Dao
public interface VehicleDao {
    @Query("SELECT * FROM vehicles")
    LiveData<List<Vehicle>> getAllVehicles();

    @Insert
    void insertVehicle(Vehicle vehicle);

    @Update
    void updateVehicle(Vehicle vehicle);

    @Delete
    void deleteVehicles(List<Vehicle> vehicles);
}
```
The Insert, Update, and Delete are all handled for us by Room, all that we need to do is annotate them.
The `getAllVehicles()` method only requires us to write a very simple SQL query.

# The Room Database
The Room Database is a singleton that holds accessors to all of our DAOs.

From the [codelabs](https://codelabs.developers.google.com/codelabs/android-room-with-a-view/#6):
> What is a Room database?
>Room is a database layer on top of an SQLite database. Room takes care of mundane tasks that you used to handle with an SQLiteOpenHelper.
>
>* Room uses the DAO to issue queries to its database.
>* By default, to avoid poor UI performance, Room doesn't allow you to issue database queries on the main thread. LiveData applies this rule by automatically running the query asynchronously on a background thread, when needed.
>* Room provides compile-time checks of SQLite statements.
>* Your Room class must be abstract and extend RoomDatabase.
>* Usually, you only need one instance of the Room database for the whole app.

As an example, here is the MPG Tracker Room Database:
```
@android.arch.persistence.room.Database(entities = {Vehicle.class, Trip.class, Expense.class}, version = 1)
public abstract class Database extends RoomDatabase {

    private static Database INSTANCE;

    public abstract VehicleDao vehicleDao();
    public abstract TripDao tripDao();
    public abstract ExpenseDao expenseDao();

    public static Database getTripsDatabase(Context context) {
        if (INSTANCE == null) {
            synchronized (Database.class) {
                if (INSTANCE == null) {
                    INSTANCE =
                            Room.databaseBuilder(context.getApplicationContext(), Database.class, "mpg-tracker-database")
                                    .build();
                }
            }
        }
        return INSTANCE;
    }

    public static void destroyInstance() {
        INSTANCE = null;
    }
}
```

# The Repository
The Repository handles data operations and provides an API to the rest of the app for data.

# The ViewModel
The ViewModel serves to communicate between the Repository and the UI. It is also used to store data for Fragments to communicate with each other.