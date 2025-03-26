## IOT Data Integration for Experience Optimization

### Business Question

**How willing are people in wearing a digital watch and how feasible and impactful is IOT in a theme park?**

### Data and Analysis

We explored the use of IOT devices (e.g., wearables, smart devices) for real time data collection. The analysis of ‘uss_survey_responses’ shows that 50.31% are willing to wear a digital watch, 31.9% are not, and 17.79% are undecided. While adoption potential is strong, a sizable uninterested group suggests a need for targeted marketing. Only satisfaction with queuing and crowd management show slight negative correlations with willingness to adopt.

Image 1: Willingness To Wear A Digital Watch At USS 

<img src="https://media-hosting.imagekit.io/fcfbf744dbb24795/5.jpg?Expires=1837607784&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=U-mPhxsWijsTbOdK-DXhE3CccD4fQD1tWaG2Qs392N0ORb667ERDSzUR1jul7EvK4HivY6CQNKASl6OrHverxJBuADs6eWfR~YhMrA8NFdsDD2D~SKPj1zO5~LvQssk9jdWX6M8SERe6SPjLG0KyEL~BxhYFEe9u6WZvES9YaySPGJ9MPccwRYzuEz~6vuP0w7e1sRhNGKzTOdFaKZuO4T4U1bkmfI5-tZ-svnCUovj-AthYCallAoGztezeas8MTeTK1FRRPrmDRJo~oBaxxhWbaGrMapgNirkUOkv70UUWGeaTk8D~GKG4VS3frJSzLGE2OP1A3M4txuj~KoI6Ug__" alt="5.jpg" width="600"/>

### Key Insights

We evaluated the impact on predictive accuracy and operational flexibility. Analysis of ‘WifiSurvey’ and ‘WifiData’ shows that IoT wearables are feasible in theme parks, supported by average download/upload speeds of 44/61 Mbps and -58 dBm signal strength. Yet, 30–40% of users report connectivity issues, requiring network improvements. While analysis of ‘HomeC’ shows that the model shows high predictive accuracy (MAE: 0.1552, RMSE: 0.0905) and is suitable for IoT use. Furnace, Living room, and Dishwasher are top power predictors; weather factors contribute minimally to energy consumption.

Image 2: Distribution Of Download And Upload Speeds At USS

<img src="https://media-hosting.imagekit.io/f567191d448d4010/6.jpg?Expires=1837607899&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=zfX2g7M6uCpCeF0yxttb27-K3ZRtUci0Mar16s7-cXZ7VToDRTo9iz8AtlpFbn-Ur9n5Dog62Lw4-qtHKGJxTBKsMPRehhW7yUI3JQ3aIGiV3GdBPqaJrx3~ebuYMbcmjPOqlfhCuGjG2zPDYMtgy9gbFwyxnFA4pXj4Qh6PhuDDS~gTcixBAXkSXL-0ezQy3dX6mLPTgwWlDFEIMsgv8HAlLFcXVjd8ZHhO06wwOkranxZ-GoV9WHVlvLnntcELG2iok6RiKIvAF-zZXoSGjv044JhnhSMS6TLBOf0LcbfoqJKXqL1UeZDN-2u4aGhIFUoe0uRI4q1-Fz6bN9dkjw__" alt="6.jpg" width="600"/>

Image 3: Wi-Fi Signal Strength Distribution At USS

<img src="https://media-hosting.imagekit.io/08aeec02d1dd48f6/7.jpg?Expires=1837607965&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=iy2RS2FnMSaggGZgljY3pCdSwmfRfWtcDFe3bV0tf2b3KrVqfTNodkAAKtNQ8KQGryRVbTlJINMXE2wWsdXraUsYoqYVWyugVu1NVIyIrHJ1cUrqz9crBJf6fMntRnmLnoHYzkzVmKOineQ12~PcPC-4UGRH-qhZgcnavwZCXV0MolOZksqZVtnGmENUVv0I4ijEElGgo0-O-3XrH13fX4ikk8344tml1UDHk-GYCCsJcFQFiKQF0fW85frsKP9T0NKAmMh~Tceym4UOscIBK6-QoFJ7Y~ceyiqFfKv1w-VQjZrDeaAG~P8a3uY50iS3OgxcL2npMWsfexRowVxw8w__" alt="7.jpg" width="600"/>

Image 4: Feature Importance From Random Forest Model 

<img src="https://media-hosting.imagekit.io/56d2103051754cd7/8.jpg?Expires=1837608039&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=Tv4GKX8GvD6KJhXq4--kkeWlRFYFS-gkzx18pcwG7Rt~SIXKQvQqVW6PBk27z~qu~Tj76DIS5BgXtMhANcSK-rSk2lsr1lgxVelYqJF4bhnaS6LFIEG8xH7T9RThwg2Ua19eDEfj4rI7VDHCsaFSSygeKF-RLJ3glUDkQwD1YDqU3DzkSGrsXG8RxonCgoB8TIhmYTkEQKBoGJ4VYY~HO3zsX6Y2fUL8d-2-lTpyaaqblbPr~7zki770S5NV7IFU8hUO8cPx0ea6Swk6vIl9cnYISLt~uu2YhREeJAbdhvwdjTOu3~NeR12WMDrbZgn-tS9G~b4zcd6EwcL7UzKaqw__" alt="8.jpg" width="600"/>


### Business Impact

Integrating IoT devices like digital watches in a theme park, as shown by the USS survey, presents significant business opportunities. Over half of the visitors are open to using these devices, highlighting the potential for enhanced guest experiences through personalized services and efficient crowd management. However, the sizable percentage of guests who are undecided or unwilling underscores the need for targeted marketing to boost IoT adoption. Additionally, improving guest satisfaction in areas like queue management could further increase willingness to use IoT devices, driving greater operational efficiency and innovation in the park.