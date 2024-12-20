[Parking.py](https://github.com/toruke/2tm1_ParkEase/blob/old-state/libs/parking/parking.py)

pour la classe Subscription :
``` python3
class Subscription:
    """ Monthly car park subscription.

    !!! Note that here the datetime class is replaced by its MyDateTime subclass, which has the add_months() method.
    """
    def __init__(self, plate, length=1, start=None):
        """Initialize a new Subscription object.

            PRE:
                - The plate of the car (must be a non-empty string).
                - The number of months for the subscription
                - The start of they object subscription
            POST: a Subscribe object are initialized with the specified or default values.
        """
        self._plate = plate
        self._length = length  # in months
        self._start = MyDateTime.now() if start is None else start

    @property
    def start(self):
        return self._start

    @property
    def end(self):
        return self._start.add_months(self._length)

    @classmethod
    def from_dict(cls, data):
        """ Transforms a dictionary into a Subscription Object.

            PRE: data is a dictionary with key-value pairs.
            POST: the dictionary object is initialized with the specified or default values.
        """
        return cls(
            data['plate'],
            data['length'],
            MyDateTime.fromtimestamp(data['start'])
        )

    def to_dict(self):
        """ Transforms a Subscription object to a dictionary

            PRE: None.
            POST: The dictionary representation of the Subscription object.
        """
        return {
            "plate": self._plate,
            "length": self._length,
            "start": self._start.timestamp()
        }

    def is_active(self):
        """ Check if the Subscription is active.

            PRE: None.
            POST: return true false if the Subscription is active.
        """
        return datetime.now() < self.end

    def was_active(self, date):
        """ Check if the Subscription was active at the specified date.

            PRE: date is a datetime.
            POST: return true if the Subscription was active at the specified date.
        """
        return date < self.end

    def extend(self, length):   # in months
        """ Increase the time of the subscription.

            PRE: length is an int
            POST: add time to the property length
        """
        self._length += length

    def __str__(self):
        """ Returns a string representation of the Subscription object.

            PRE: None.
            POST: The string representation of the Subscription object
        """
        return f"Plate : {self._plate}\nStart : {self._start.strftime("%d/%m/%Y à %H:%M:%S")}\nEnd : {self.end.strftime("%d/%m/%Y à %H:%M:%S")}"
```

pour la classe ParkEaseGui j'ai fait les specs pour la methode toggle_fullscreen:
```python

    def toggle_fullscreen(self):
        """
    Bascule entre le mode plein écran et le mode fenêtre normale.

    PRE :
        - La fenêtre principale (self.fenetre) est déjà initialisée et visible à l'écran.
        - L'attribut "-fullscreen" de tkinter est supporté par le système d'exploitation.

    POST :
        - L'état plein écran de la fenêtre est inversé.
        - Si la fenêtre était en mode plein écran, elle repasse en mode fenêtre normale.
        - Si la fenêtre était en mode fenêtre normale, elle passe en mode plein écran.
    """
        is_fullscreen = self.fenetre.attributes("-fullscreen")
        self.fenetre.attributes("-fullscreen", not is_fullscreen)

```