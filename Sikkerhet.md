Vår backend benytter seg av restify, som automatisk sikrer mot SQL-injection.

Vi benytter en selvbygd middleware mellom restify og frontend som sikrer REST-ressursene fra å aksesseres av uautoriserte brukere.