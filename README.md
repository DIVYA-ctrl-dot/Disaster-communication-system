# Disaster-communication-system
 Develop a satellite communication model for disaster response teams in areas with damaged communication infrastructure.

import requests
import json

class DisasterCommunicationSystem:
    def __init__(self, server_url):
        self.server_url = server_url

    def send_message(self, message):
        data = {'message': message}
        response = requests.post(self.server_url + '/send_message', json=data)
        if response.status_code == 200:
            print('Message sent successfully')
        else:
            print('Error sending message')

    def get_messages(self):
        response = requests.get(self.server_url + '/get_messages')
        if response.status_code == 200:
            messages = json.loads(response.text)
            return messages
        else:
            return None

    def send_location(self, latitude, longitude):
        data = {'latitude': latitude, 'longitude': longitude}
        response = requests.post(self.server_url + '/send_location', json=data)
        if response.status_code == 200:
            print('Location sent successfully')
        else:
            print('Error sending location')

    def get_emergency_alerts(self):
        response = requests.get(self.server_url + '/get_emergency_alerts')
        if response.status_code == 200:
            alerts = json.loads(response.text)
            return alerts
        else:
            return None

# Usage
server_url = 'https://example.com/disaster_communication_system'
system = DisasterCommunicationSystem(server_url)
system.send_message('Hello, this is a test message')
messages = system.get_messages()
system.send_location(37.7749, -122.4194)
alerts = system.get_emergency_alerts()
