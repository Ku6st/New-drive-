# New-drive-
from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.gridlayout import GridLayout
from kivy.uix.label import Label
from kivy.uix.button import Button
from kivy.core.window import Window


class DriveGuardApp(App):

    def build(self):

        Window.size = (400, 700)

        root = BoxLayout(
            orientation="vertical",
            padding=15,
            spacing=10
        )

        # -------------------------
        # TITLE
        # -------------------------

        title = Label(
            text="DriveGuard",
            font_size=32,
            bold=True,
            size_hint_y=None,
            height=60
        )

        root.add_widget(title)

        subtitle = Label(
            text="Smart Driver Assistance",
            font_size=16,
            size_hint_y=None,
            height=35
        )

        root.add_widget(subtitle)

        # -------------------------
        # SAFETY WARNING
        # -------------------------

        warning = Label(
            text=(
                "⚠ WARNING\n"
                "DriveGuard does NOT control the vehicle.\n"
                "AI and speed/distance estimates may be inaccurate."
            ),
            font_size=13,
            size_hint_y=None,
            height=75
        )

        root.add_widget(warning)

        # -------------------------
        # STATUS
        # -------------------------

        status = GridLayout(
            cols=2,
            spacing=8,
            size_hint_y=None,
            height=230
        )

        status.add_widget(Label(text="GPS"))
        self.gps_label = Label(text="Waiting...")
        status.add_widget(self.gps_label)

        status.add_widget(Label(text="Speed"))
        self.speed_label = Label(text="-- km/h")
        status.add_widget(self.speed_label)

        status.add_widget(Label(text="Speed Status"))
        self.speed_status = Label(text="Monitoring...")
        status.add_widget(self.speed_status)

        status.add_widget(Label(text="Traffic Sign"))
        self.sign_label = Label(text="None detected")
        status.add_widget(self.sign_label)

        status.add_widget(Label(text="Pothole"))
        self.pothole_label = Label(text="None detected")
        status.add_widget(self.pothole_label)

        status.add_widget(Label(text="Voice"))
        self.voice_label = Label(text="Ready")
        status.add_widget(self.voice_label)

        status.add_widget(Label(text="Family Sharing"))
        self.family_label = Label(text="OFF")
        status.add_widget(self.family_label)

        status.add_widget(Label(text="Emergency"))
        self.emergency_label = Label(text="Normal")
        status.add_widget(self.emergency_label)

        root.add_widget(status)

        # -------------------------
        # CAMERA
        # -------------------------

        camera_button = Button(
            text="LIVE CAMERA\nAI DETECTION",
            size_hint_y=None,
            height=100
        )

        root.add_widget(camera_button)

        # -------------------------
        # FAMILY SHARING
        # -------------------------

        family_button = Button(
            text="Enable Family Live Sharing",
            size_hint_y=None,
            height=55
        )

        family_button.bind(
            on_press=self.enable_family
        )

        root.add_widget(family_button)

        # -------------------------
        # I'M OK
        # -------------------------

        ok_button = Button(
            text="I'M OK",
            size_hint_y=None,
            height=70
        )

        ok_button.bind(
            on_press=self.driver_ok
        )

        root.add_widget(ok_button)

        return root

    # -------------------------
    # FAMILY SHARING
    # -------------------------

    def enable_family(self, instance):

        self.family_label.text = "ON"
        self.voice_label.text = "Family sharing enabled"

    # -------------------------
    # DRIVER OK
    # -------------------------

    def driver_ok(self, instance):

        self.emergency_label.text = "Driver OK"
        self.voice_label.text = "Emergency cancelled"


if __name__ == "__main__":
    DriveGuardApp().run()
