# Weather Forecast

ამინდის პროგნოზის აპლიკაცია API-ის გამოყენებით

### მოკლე აღწერა

1. გამოიყენეთ უფასო API [Open-Meteo](https://open-meteo.com/), რომელსაც გასაღები (API key) არ სჭირდება.
2. მომხმარებელს ეკრანიდან შემოაქვს ქალაქის სახელი. მაგ: Tbilisi
3. ქალაქის კოორდინატების (latitude, longitude) მისაღებად გამოიყენეთ მისამართი: https://geocoding-api.open-meteo.com/v1/search?name=Tbilisi&count=1
4. თუ ქალაქი ვერ მოიძებნა (პასუხში არ არის **results**), დაბეჭდეთ: City not found
5. მიღებული კოორდინატებით გამოითხოვეთ ამინდის პროგნოზი: https://api.open-meteo.com/v1/forecast?latitude=41.69&longitude=44.83&current=temperature_2m,wind_speed_10m&daily=temperature_2m_max,temperature_2m_min&timezone=auto
6. ეკრანზე დაბეჭდეთ:
   - მიმდინარე ტემპერატურა და ქარის სიჩქარე
   - მომდევნო 7 დღის მინიმალური და მაქსიმალური ტემპერატურა, თარიღებთან ერთად
7. API-სთან დასაკავშირებლად გამოიყენეთ **requests** ბიბლიოთეკა.
8. მომხმარებლის მოძებნილი ქალაქები და მიღებული ტემპერატურა შეინახეთ history.txt ფაილში.

#### დამატებითი დავალება

1. დაამატეთ **weather_code** პარამეტრი და დაბეჭდეთ ამინდის აღწერა (მაგ: მზიანი, წვიმა, თოვლი).
2. მომხმარებელმა აირჩიოს ტემპერატურის ერთეული: Celsius ან Fahrenheit.

#### DOCS
1. API-ის დოკუმენტაცია: [Open-Meteo Docs](https://open-meteo.com/en/docs)
