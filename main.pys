from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.label import Label
from kivy.uix.textinput import TextInput
from kivy.uix.button import Button
from kivy.core.window import Window

class AtaAI(App):
    def build(self):
        Window.clearcolor = (0.08, 0.08, 0.09, 1)

        layout = BoxLayout(
            orientation="vertical",
            padding=15,
            spacing=12
        )

        title = Label(
            text="[b]AtaAI[/b]\nPersonal AI Assistant",
            markup=True,
            font_size=27,
            size_hint_y=0.2
        )

        self.chat = Label(
            text="Сәлем! Мен AtaAI көмекшісімін.\nМаған сұрақ қой!",
            halign="left",
            valign="top",
            size_hint_y=0.7
        )
        self.chat.bind(size=self.chat.setter("text_size"))

        self.message = TextInput(
            hint_text="Хабарлама жаз...",
            multiline=False,
            size_hint_y=0.12
        )

        send = Button(
            text="Жіберу",
            size_hint_y=0.12,
            background_color=(0.7, 0.3, 0.2, 1)
        )
        send.bind(on_press=self.send_message)

        layout.add_widget(title)
        layout.add_widget(self.chat)
        layout.add_widget(self.message)
        layout.add_widget(send)

        return layout

    def send_message(self, instance):
        text = self.message.text.strip()
        if text:
            self.chat.text += f"\n\nСен: {text}\nAtaAI: Әзірге AI моделін қосу қажет."
            self.message.text = ""

AtaAI().run()
