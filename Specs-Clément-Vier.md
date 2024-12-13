J'ai spécifié la class Parking du fichier: [parking.py](https://github.com/toruke/2tm1_ParkEase/blob/old-state/libs/parking/parking.py)


``` python3
class Parking:
    """ Represents an entire parking lot, including the available spaces and the cars it contains.
    It stores also the cars that already been in one time.
    """

    def __init__(self, cars_in=None, cars_out=None, spaces=None, num_of_floors=4, spaces_per_floor=48):
        """Initializes a new Parking object.

        PRE:
            - `cars_in` and `cars_out` are lists of Car objects or None (default: empty list).
            - `spaces` is an integer specifying the total number of spaces, or None (default: calculated from `num_of_floors` and `spaces_per_floor`).
            - `num_of_floors` and `spaces_per_floor` are positive integers.
        POST: The parking lot is initialized with the specified or default values.
        RAISE: ValueError if `num_of_floors` or `spaces_per_floor` is not positive.
        """
        if num_of_floors <= 0 or spaces_per_floor <= 0:
            raise ValueError('num_of_floors and spaces_per_floor must be positive integers.')
        self._cars_in = [] if cars_in is None else cars_in
        self._cars_out = [] if cars_out is None else cars_out
        self._spaces = num_of_floors * spaces_per_floor if spaces is None else spaces

    @property
    def all_cars(self):
        """ Return a list of all Car objects in the parking lot. (including `cars_in` and `cars_out`)

        PRE: None.
        POST: A list of all Car objects in the parking lot.
        """
        return self._cars_in + self._cars_out

    @property
    def get_all_tickets(self):
        """ Return a list of all Ticket objects in the parking lot.

        PRE: self.all_cars must not be empty.
        POST: A list of all Ticket objects in the parking lot.
        """
        all_tickets = []
        for car in self._cars_in + self._cars_out:
            all_tickets += car.tickets
        return all_tickets

    @classmethod
    def from_dict(cls, data):
        """ Transforms a dictionary into a Parking object.

        PRE: data is a dictionary with key-value pairs from a previous transformation of a Parking object into a dict.
        POST: The parking lot is initialized with the specified or default values.
        """
        return cls(
            list(map(lambda c: Car.from_dict(c), data['cars_in'])),
            list(map(lambda c: Car.from_dict(c), data['cars_out'])),
            data['spaces']
        )

    def to_dict(self):
        """ Transforms a Parking object to a dictionary.

        PRE: None.
        POST: The parking lot is initialized with the specified or default values.
        """
        return {
            'cars_in': list(map(lambda c: c.to_dict(), self._cars_in)),
            'cars_out': list(map(lambda c: c.to_dict(), self._cars_out)),
            'spaces': self._spaces
        }

    def add_car(self, plate):
        """ If the car didn't already exist in `cars_out`, a new Car object is created and the car correspondant to the `plate` is added into `cars_in`.
        A Ticket object is added to the specified car.
        It also sends an alert when the parking lot is almost full. (10% capacity remains)

        PRE: `plate` is a string referring to a car (not) in the parking lot.
        POST:
            - Adds the Car object to `cars_in`
            - Create a new Ticket object to the car.
            - Send an alert if it remains less than 10% of the parking lot capacity.
        RAISE:
            - ParkingFull if there are no available spaces (av_spaces() returns 0).
            - ValueError if car already exists in the parking lot.
        """
        if self.av_spaces() == 0:
            raise ParkingFull("There are no available spaces in the parking lot.")
        if plate in list(map(lambda c: c.plate, self._cars_in)):
            raise ValueError(f'Car with plate {plate} already exists.')

        # If the car park is almost full, send an alert
        if self.av_spaces() / self._spaces <= ALERT_THRESHOLD:
            self.send_alert()

        if plate in list(map(lambda c: c.plate, self._cars_out)):
            car = list(filter(lambda c: c.plate == plate, self._cars_out))[0]
            self._cars_out.remove(car)
        else:
            car = Car(plate)

        car.add_ticket()
        self._cars_in.append(car)

    def rmv_car(self, plate):
        """ Removes a car from `cars_in` if it exists to add it in `cars_out`.
        It also calculates the amount to be paid by the consumer and return it.

        PRE: The plate of the car that is to be removed.
        POST:
            - Removes the car from `cars_in` and add it to `cars_out`.
            - Returns the amount to be paid by the consumer.
        RAISE: ValueError if a car with the corresponding plate does not exist in the parking lot.
        """
        if plate not in list(map(lambda c: c.plate, self._cars_in)):
            raise ValueError(f"Car with plate {plate} isn't in the parking lot.")
        car = list(filter(lambda c: c.plate == plate, self._cars_in))[0]
        self._cars_in.remove(car)
        self._cars_out.append(car)
        return car.last_ticket.parked_time, car.checkout(), car.sub

    def new_car(self, plate):
        """ In the case a car needs to be created without being added to `cars_in`.

        PRE: `plate` needs to be a string.
        POST: Adds a new Car object to `cars_out` with the specified `plate`.
        """
        new_car = Car(plate)
        self._cars_out.append(new_car)
        return new_car

    def av_spaces(self):
        """ Returns the total number of spaces available in the parking lot.

        PRE: None.
        POST: The number of spaces available.
        """
        return self._spaces - len(self._cars_in)

    def send_alert(self):
        """ Send an alert when the parking lot is almost full.

        PRE: None.
        POST: Print a message in the terminal.
        """
        print(f"Alert: The car park is almost full! There are only {self.av_spaces()} spaces available.")

    def __str__(self):
        """ Returns a string representation of the Parking object.

        PRE: None.
        POST: The string representation of the Parking object.
        """
        return f"There is {self.av_spaces()} spaces available."
```