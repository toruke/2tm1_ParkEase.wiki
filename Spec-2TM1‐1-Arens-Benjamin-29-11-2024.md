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

pour la classe ParkEaseGui:
```python
class ParkEaseGUI:
    """
    Classe responsable de l'interface graphique pour le système de gestion de parking.

    Attributs :
        parking (Parking) : Instance du système de gestion de parking.
        fenetre (tk.Tk) : Fenêtre principale de l'application.
        largeur_fenetre (int) : Largeur de la fenêtre.
        hauteur_fenetre (int) : Hauteur de la fenêtre.
        champ_texte_manage (tk.Entry) : Champ de texte pour saisir une plaque.
        label_resultat (tk.Label) : Label pour afficher les résultats ou messages.
    """
    def __init__(self, parking):
        """
        Initialise l'interface graphique avec les composants nécessaires.

        PRE : Une instance de la classe Parking est disponible.
        POST : La fenêtre principale et les widgets de l'application sont initialisés et affichés.

        Args:
            parking (Parking) : Instance du système de gestion de parking.
        """
        self.parking = parking
        self.fenetre = tk.Tk()
        self.fenetre.title("ParkEase")
        self.fenetre.attributes("-fullscreen", False)
        self.largeur_fenetre = 1400
        self.hauteur_fenetre = 1050
        self.centrer_fenetre()
        self.creer_widgets()
        self.fenetre.mainloop()

    def centrer_fenetre(self):
        """
        Centre la fenêtre principale sur l'écran.

        PRE : Les dimensions de l'écran et de la fenêtre sont définies.
        POST : La fenêtre est centrée sur l'écran.
        """
        largeur_ecran = self.fenetre.winfo_screenwidth()
        hauteur_ecran = self.fenetre.winfo_screenheight()
        x = (largeur_ecran // 2) - (self.largeur_fenetre // 2)
        y = (hauteur_ecran // 2) - (self.hauteur_fenetre // 2)
        self.fenetre.geometry(f"{self.largeur_fenetre}x{self.hauteur_fenetre}+{x}+{y}")

    def creer_widgets(self):
        """
        Crée et organise tous les widgets de l'interface utilisateur avec une mise en page mise à jour.

        PRE : La fenêtre principale est initialisée.
        POST : Les widgets sont réorganisés avec les boutons à gauche et les résultats à droite.
        """
        # Cadre gauche pour les boutons et le champ texte
        frame_gauche = tk.Frame(self.fenetre)
        frame_gauche.grid(row=0, column=0, padx=10, pady=10, sticky="n")

        label = tk.Label(frame_gauche, text="Bienvenue dans le Parking ! \nVeuillez introduire votre plaque : ")
        label.pack(pady=10)

        fullscreen = tk.Button(frame_gauche, text="Fullscreen", command=self.toggle_fullscreen)
        fullscreen.pack(pady=5)

        self.champ_texte_manage = tk.Entry(frame_gauche, width=30)
        self.champ_texte_manage.pack(pady=5)

        bouton_in = tk.Button(frame_gauche, text="Entre", bg="blue", fg="white", width=20, height=2,
                              command=self.in_plate)
        bouton_in.pack(pady=5)

        bouton_out = tk.Button(frame_gauche, text="Sortie", bg="red", fg="white", width=20, height=2,
                               command=self.out_plate)
        bouton_out.pack(pady=5)

        bouton_space = tk.Button(frame_gauche, text="Espace", bg="black", fg="white", width=25, height=2,
                                 command=self.spaces)
        bouton_space.pack(pady=5)

        bouton_report = tk.Button(frame_gauche, text="Rapport", bg="green", fg="white", width=25, height=2,
                                  command=self.report)
        bouton_report.pack(pady=5)

        # Cadre droit pour les résultats
        frame_droit = tk.Frame(self.fenetre)
        frame_droit.grid(row=0, column=1, padx=10, pady=10, sticky="n")

        self.label_resultat = tk.Label(frame_droit, text="", fg="blue", justify="left", anchor="n", wraplength=300)
        self.label_resultat.pack(pady=10)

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

    def in_plate(self):
        """
        Récupère le texte saisi dans le champ de texte et ajoute la plaque au système de parking.
        Met à jour le label pour confirmer l'ajout.

        PRE : Une plaque valide est saisie dans le champ de texte.
        POST : La plaque est ajoutée au système de parking et un message de confirmation est affiché.
        """
        text = self.champ_texte_manage.get()
        try:
            self.parking.add_car(text)
            self.label_resultat.config(text=f"La plaque : {text} a bien été ajoutée")
        except ValueError as e:
            self.label_resultat.config(text=e)

    def out_plate(self):
        """
        Récupère le texte saisi dans le champ de texte et supprime la plaque du système de parking.
        Met à jour le label pour confirmer la suppression.

        PRE : Une plaque valide est saisie dans le champ de texte.
        POST : La plaque est supprimée du système de parking et un message de confirmation est affiché.
        """
        text = self.champ_texte_manage.get()
        try:
            self.parking.rmv_car(text)
            self.label_resultat.config(text=f"La plaque : {text} a bien été supprimée")
        except ValueError as e:
            self.label_resultat.config(text=e)

    def spaces(self):
        """
        Affiche les espaces disponibles dans le système de parking.
        Met à jour le label pour afficher cette information.

        PRE : Le système de parking est initialisé.
        POST : Les informations sur les espaces disponibles sont affichées.
        """
        self.label_resultat.config(text=str(self.parking))

    def report(self):
        """
        Génère un rapport sur le système de parking.
        Met à jour le label pour afficher les données du rapport.

        PRE : Le système de parking est initialisé.
        POST : Les données du rapport sont générées et affichées.
        """
        report = Report(self.parking)
        report.add_data()
        self.label_resultat.config(text=str(report))
```