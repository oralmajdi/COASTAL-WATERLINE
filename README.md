# COASTAL WATERLINE | Track 1: Environment

# COASTAL WATERLINE + COASTAL BREEZE
Oral Majdi Abdel Hafiz Yousef — Fatima College of Health Sciences, Al Dhafra | Tatweer Hackathon 2026
Reference: the seven-slide concept supplied as Naseem Al Dhafra. The two original project names and the fixed cutoff at 80% RH are retained, as instructed.

## 1. The challenge
Summer heat and coastal humidity at Al Marfa and Al Sila can limit public outdoor activity and affect local business footfall. The reference describes 40°C+ heat and 75–90% humidity; these are scenario inputs rather than confirmed averages. The traditional comparison considers fixed mist systems relying on municipal desalinated water and grid power, without intelligent presence and humidity controls. This is an illustrative system comparison, not a measured survey of every installation in Al Ain or Makkah.

## 2. COASTAL WATERLINE (Track 1: Environment)
- Proposed 100% off-grid solar atmospheric water harvesting plus passive radiative cooling. Water production, net energy and costs require field measurement.
- DHT22 temperature/humidity, PIR motion, calculated dew point, fixed 80% RH cutoff. Below 80% and at 28°C or above, detected visitors can receive micro-mist plus airflow if modeled water, wind and energy conditions permit. At 80% and above, mist off; fan-only airflow when visitors and power permit. At an empty track, the public fan and mist remain off while eligible harvesting and storage can continue.
- Fixed shaded walking and cycling route cooling arches with buried heat-resistant insulated HDPE/PEX pipes. Central protected water bank supplies the proposed network, subject to appropriate water-quality requirements.
- All eligible overflow after the reserve fills is directed to approved mangrove and waterfront greenery irrigation. The target is reduced waste and municipal water dependence. No panel rinsing or wave-energy feature.
- Illuminated transparent condensation showcases demonstrate harvesting; drinking-water refills and public aerosol mist use require appropriate treatment, testing and approval. Reuse near protected ecosystems requires site approval. No actual potable-water or carbon-free claim.

## 3. COASTAL BREEZE (Track 2: Community)
- Solar-powered wind-resistant mobile fans at beach cafés, family seating, camping zones and productive-family booths; youth operate, maintain and rent units.
- Cooled sunset/night beach hubs, proposed 4:30 PM to midnight window. Test potential 8–10°C perceived cooling under suitable conditions.
- Sensor-triggered Smart Cooling Arches for twilight runs and cycling challenges.
- Eco-tourism: transparent illuminated water-condensation showcases and potential approved reusable bottle refills before mangrove kayaking.
- Interactive QR pass: every proposed mobile fan links to its cooling spots and demonstration rewards for productive-family booths, fishing charters and date farms. Actual discounts and partners require agreements.
- Pilot target: a 45–60 minute visitor-stay uplift, more booth visits and local rental activity, to be measured. Not demonstrated outcomes.

## 4. Working digital MVP
Open index.html and choose English or Arabic. The reference scenario presets are Al Marfa Summer Peak (42°C / 65% RH / occupied), Al Sila Humidity >80% (36°C / 85% RH / occupied), and Empty Track (39°C / 72% RH / unoccupied). The supplied illustrative water potential, comfort and stay formulas are exposed in COASTAL BREEZE with explicit labels. The shared controller uses the Magnus dew-point estimate rather than the rough shortcut in the supplied initial code. COASTAL WATERLINE also includes a power- and coil-limited water-recovery model, and the underground pipe comparison. The QR encoder uses the public HTTPS site URL after hosting. The site does not conduct actual reservations, transactions, field tests, cooling or water generation.
The ESP32 sketch retains the user-provided DHT22/PIR and relay-command logic with temperature threshold 28°C and RH >=80% mist-off. It includes interlock checks and defaults to disabled physical outputs. Native C++ decision tests passed. Arduino ESP32 compilation/flashing and physical deployment remain unverified.

## 5. Model comparison and impact
Design goals: 100% solar and harvested water, 5–10°C perceived cooling, and a 45–60 minute uplift in time spent by visitors. The model is not proof of these outcomes. Compare network water, energy, wind/wetting, actual recovered/approved reuse volume, perceived comfort, visitor stay and booth sales. No zero lifecycle carbon or verified savings claim.

## 6. User testing
Two earlier anonymous usability feedback exports are included per track. These are preserved unchanged. They are self-reported and concern the earlier software prototype. The example quotes in the supplied reference include placeholder names and unconfirmed statements; they are not substituted for the actual records. New features have passed automated mock-DOM software tests and portable C++ tests, not new participant testing or physical validation.

## 7. Roadmap
Phase 1: one proposed solar condensation hub + eight mobile fans at Al Marfa Corniche.
Phase 2: Al Sila waterfront, camping zones and Liwa festival grounds.
Phase 3: QR rewards with willing coastal businesses.
