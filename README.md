<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Кибла Компас | С ручным вводом города</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background: linear-gradient(135deg, #0a2e1a, #0a5c2a);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            padding: 20px;
        }

        .container {
            max-width: 550px;
            width: 100%;
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(12px);
            border-radius: 40px;
            padding: 25px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
            border: 1px solid rgba(255,215,0,0.3);
            text-align: center;
        }

        h1 {
            color: #ffd700;
            font-size: 1.8rem;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .subtitle {
            color: rgba(255,255,255,0.8);
            font-size: 0.9rem;
            margin-bottom: 20px;
        }

        /* Компас */
        .compass-container {
            position: relative;
            width: 260px;
            height: 260px;
            margin: 0 auto 20px;
        }

        .compass-bg {
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, #1a1a2e, #0a0a1a);
            border-radius: 50%;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5), inset 0 0 30px rgba(0,0,0,0.3);
            position: relative;
            border: 3px solid #ffd700;
        }

        .direction-label {
            position: absolute;
            font-size: 14px;
            font-weight: bold;
            color: white;
            text-shadow: 0 0 3px black;
        }

        .north { top: 5px; left: 50%; transform: translateX(-50%); color: #ff6666; }
        .south { bottom: 5px; left: 50%; transform: translateX(-50%); }
        .east { right: 8px; top: 50%; transform: translateY(-50%); }
        .west { left: 8px; top: 50%; transform: translateY(-50%); }

        .compass-needle {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 10px;
            height: 110px;
            transform-origin: 50% 0%;
            transform: translate(-50%, -100%) rotate(0deg);
            transition: transform 0.2s ease;
            z-index: 10;
        }

        .needle-north {
            position: absolute;
            bottom: 0;
            left: -4px;
            width: 0;
            height: 0;
            border-left: 5px solid transparent;
            border-right: 5px solid transparent;
            border-bottom: 55px solid #ff4444;
        }

        .needle-south {
            position: absolute;
            top: 0;
            left: -4px;
            width: 0;
            height: 0;
            border-left: 5px solid transparent;
            border-right: 5px solid transparent;
            border-top: 55px solid #aaaaaa;
        }

        .center-dot {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 14px;
            height: 14px;
            background: #ffd700;
            border-radius: 50%;
            transform: translate(-50%, -50%);
            z-index: 15;
            box-shadow: 0 0 10px gold;
        }

        .qibla-indicator {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 4px;
            height: 120px;
            background: linear-gradient(to bottom, #00ff88, #00cc66);
            transform-origin: 50% 0%;
            transform: translate(-50%, -100%) rotate(0deg);
            border-radius: 4px;
            z-index: 12;
            opacity: 0.9;
        }

        .qibla-indicator::after {
            content: '🕋';
            position: absolute;
            bottom: -22px;
            left: -10px;
            font-size: 18px;
        }

        /* Ручной ввод города */
        .manual-input {
            background: rgba(0,0,0,0.5);
            border-radius: 20px;
            padding: 15px;
            margin-bottom: 15px;
        }

        .manual-input h3 {
            color: #ffd700;
            margin-bottom: 10px;
            font-size: 1rem;
        }

        .city-input-group {
            display: flex;
            gap: 10px;
            margin-bottom: 10px;
        }

        .city-input-group input {
            flex: 1;
            padding: 12px;
            border: 2px solid #ffd700;
            border-radius: 30px;
            background: rgba(0,0,0,0.7);
            color: white;
            font-size: 1rem;
        }

        .city-input-group button {
            background: #ffd700;
            color: #1a472a;
            border: none;
            padding: 12px 20px;
            border-radius: 30px;
            font-weight: bold;
            cursor: pointer;
            width: auto;
            margin: 0;
        }

        .city-presets {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            justify-content: center;
        }

        .city-preset {
            background: #2d6a2d;
            color: white;
            border: none;
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            cursor: pointer;
            width: auto;
            margin: 0;
        }

        /* Информация */
        .info-card {
            background: rgba(0,0,0,0.5);
            border-radius: 20px;
            padding: 15px;
            margin-bottom: 15px;
        }

        .direction-value {
            font-size: 1.8rem;
            font-weight: bold;
            color: #ffd700;
        }

        .status-text {
            color: #ffd700;
            font-size: 0.85rem;
            margin-top: 8px;
        }

        .vibration-status {
            color: #00ff88;
            font-size: 0.75rem;
            margin-top: 5px;
        }

        .location-info {
            background: rgba(0,0,0,0.5);
            border-radius: 15px;
            padding: 10px;
            margin-top: 10px;
            font-size: 0.75rem;
            color: #ccc;
        }

        .note {
            font-size: 0.7rem;
            color: rgba(255,255,255,0.5);
            margin-top: 15px;
        }

        @media (max-width: 500px) {
            .compass-container { width: 220px; height: 220px; }
            .compass-needle { height: 90px; }
            .needle-north { border-bottom: 45px solid #ff4444; }
            .needle-south { border-top: 45px solid #aaaaaa; }
            .qibla-indicator { height: 100px; }
            h1 { font-size: 1.4rem; }
            .city-input-group { flex-direction: column; }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>
            <span>🕋</span> Кибла Компас <span>🧭</span>
        </h1>
        <div class="subtitle">Направление на Мекку | Работает на телефоне и ПК</div>

        <div class="compass-container">
            <div class="compass-bg" id="compassBg">
                <div class="direction-label north">N</div>
                <div class="direction-label south">S</div>
                <div class="direction-label east">E</div>
                <div class="direction-label west">W</div>
                
                <div class="compass-needle" id="compassNeedle">
                    <div class="needle-north"></div>
                    <div class="needle-south"></div>
                </div>
                
                <div class="qibla-indicator" id="qiblaIndicator"></div>
                <div class="center-dot"></div>
            </div>
        </div>

        <!-- Ручной ввод города -->
        <div class="manual-input">
            <h3>📍 Введите ваш город для определения Киблы</h3>
            <div class="city-input-group">
                <input type="text" id="cityInput" placeholder="Например: Москва, Грозный, Казань">
                <button id="searchCityBtn">🔍 Найти</button>
            </div>
            <div class="city-presets">
                <button class="city-preset" data-city="Москва">Москва</button>
                <button class="city-preset" data-city="Санкт-Петербург">СПб</button>
                <button class="city-preset" data-city="Грозный">Грозный</button>
                <button class="city-preset" data-city="Казань">Казань</button>
                <button class="city-preset" data-city="Махачкала">Махачкала</button>
                <button class="city-preset" data-city="Назрань">Назрань</button>
                <button class="city-preset" data-city="Нальчик">Нальчик</button>
            </div>
        </div>

        <div class="info-card">
            <div class="direction-value" id="directionText">--° / --°</div>
            <div class="status-text" id="statusText">🔄 Выберите город или разрешите геолокацию</div>
            <div class="vibration-status" id="vibrationStatus">📳 Направление верное → вибрация</div>
        </div>

        <div class="location-info" id="locationInfo">
            📍 Не выбран город
        </div>

        <button id="useGeoBtn">📍 Использовать геолокацию телефона</button>
        
        <div class="note">
            🧭 На телефоне: используйте компас (зелёная стрелка)<br>
            💻 На компьютере: просто смотрите угол Киблы (стрелка неподвижна)<br>
            📳 Когда зелёная стрелка совпадает с направлением — вибрация!
        </div>
    </div>

    <script>
        // Координаты Каабы
        const KAABA_LAT = 21.4225;
        const KAABA_LON = 39.8262;
        
        // База данных городов России и СНГ
        const citiesDB = {
            'москва': { lat: 55.7558, lon: 37.6173 },
            'санкт-петербург': { lat: 59.9343, lon: 30.3351 },
            'спб': { lat: 59.9343, lon: 30.3351 },
            'грозный': { lat: 43.3180, lon: 45.6983 },
            'казань': { lat: 55.7887, lon: 49.1221 },
            'махачкала': { lat: 42.9849, lon: 47.5046 },
            'назрань': { lat: 43.2258, lon: 44.7646 },
            'нальчик': { lat: 43.4851, lon: 43.6072 },
            'владикавказ': { lat: 43.0249, lon: 44.6813 },
            'черкесск': { lat: 44.2269, lon: 42.0468 },
            'майкоп': { lat: 44.6098, lon: 40.1007 },
            'астрахань': { lat: 46.3497, lon: 48.0408 },
            'волгоград': { lat: 48.7080, lon: 44.5133 },
            'ростов-на-дону': { lat: 47.2357, lon: 39.7015 },
            'краснодар': { lat: 45.0355, lon: 38.9750 },
            'сочи': { lat: 43.5855, lon: 39.7231 },
            'екатеринбург': { lat: 56.8389, lon: 60.6057 },
            'новосибирск': { lat: 55.0084, lon: 82.9357 },
            'уфа': { lat: 54.7355, lon: 55.9919 },
            'челябинск': { lat: 55.1644, lon: 61.4368 },
            'самара': { lat: 53.1959, lon: 50.1002 },
            'нижний новгород': { lat: 56.2965, lon: 43.9361 }
        };
        
        let currentLat = null;
        let currentLon = null;
        let currentHeading = 0;
        let qiblaAngle = 0;
        let lastVibrationTime = 0;
        let useCompass = false;  // Флаг использования компаса
        
        // DOM элементы
        const compassNeedle = document.getElementById('compassNeedle');
        const qiblaIndicator = document.getElementById('qiblaIndicator');
        const directionText = document.getElementById('directionText');
        const statusText = document.getElementById('statusText');
        const locationInfo = document.getElementById('locationInfo');
        const vibrationStatus = document.getElementById('vibrationStatus');
        
        // Функция вибрации
        function vibrate() {
            if (navigator.vibrate) {
                navigator.vibrate(200);
                vibrationStatus.innerHTML = '📳 ВИБРАЦИЯ! Направление верное!';
                vibrationStatus.style.color = '#00ff88';
                setTimeout(() => {
                    vibrationStatus.innerHTML = '📳 Направление верное → вибрация';
                    vibrationStatus.style.color = '#00ff88';
                }, 1500);
            }
        }
        
        // Вычисление угла Киблы
        function calculateQiblaAngle(lat, lon) {
            const lat1 = lat * Math.PI / 180;
            const lon1 = lon * Math.PI / 180;
            const lat2 = KAABA_LAT * Math.PI / 180;
            const lon2 = KAABA_LON * Math.PI / 180;
            
            const dLon = lon2 - lon1;
            const y = Math.sin(dLon) * Math.cos(lat2);
            const x = Math.cos(lat1) * Math.sin(lat2) - Math.sin(lat1) * Math.cos(lat2) * Math.cos(dLon);
            
            let angle = Math.atan2(y, x) * 180 / Math.PI;
            angle = (angle + 360) % 360;
            return angle;
        }
        
        // Обновление компаса
        function updateCompass() {
            if (useCompass && currentHeading !== null) {
                const needleRotation = -currentHeading;
                compassNeedle.style.transform = `translate(-50%, -100%) rotate(${needleRotation}deg)`;
                
                const qiblaRotation = qiblaAngle - currentHeading;
                qiblaIndicator.style.transform = `translate(-50%, -100%) rotate(${qiblaRotation}deg)`;
                
                // Проверка совпадения для вибрации
                let diff = Math.abs(qiblaAngle - currentHeading);
                diff = Math.min(diff, 360 - diff);
                
                if (diff < 5) {
                    const now = Date.now();
                    if (now - lastVibrationTime > 2000) {
                        lastVibrationTime = now;
                        vibrate();
                    }
                }
                
                directionText.innerHTML = `${Math.round(currentHeading)}° / Кибла: ${Math.round(qiblaAngle)}°`;
            } else {
                // Режим без компаса (ПК) - просто показываем угол
                directionText.innerHTML = `Кибла: ${Math.round(qiblaAngle)}° от севера`;
                compassNeedle.style.transform = `translate(-50%, -100%) rotate(0deg)`;
                qiblaIndicator.style.transform = `translate(-50%, -100%) rotate(${qiblaAngle}deg)`;
            }
        }
        
        // Установка координат из города
        function setCityCoordinates(cityName) {
            const normalized = cityName.toLowerCase().trim();
            let cityData = null;
            
            // Поиск в базе
            for (const [key, value] of Object.entries(citiesDB)) {
                if (normalized === key || normalized.includes(key)) {
                    cityData = value;
                    break;
                }
            }
            
            if (cityData) {
                currentLat = cityData.lat;
                currentLon = cityData.lon;
                qiblaAngle = calculateQiblaAngle(currentLat, currentLon);
                locationInfo.innerHTML = `📍 ${cityName} | Широта: ${currentLat.toFixed(4)}° | Долгота: ${currentLon.toFixed(4)}°<br>🕋 Кибла: ${Math.round(qiblaAngle)}° от севера`;
                statusText.innerHTML = '✅ Город выбран! Направление на Киблу определено';
                updateCompass();
                return true;
            } else {
                statusText.innerHTML = '❌ Город не найден. Попробуйте другой или используйте геолокацию';
                return false;
            }
        }
        
        // Поиск города через API (если нет в базе)
        async function searchCity(cityName) {
            statusText.innerHTML = '🔍 Поиск города...';
            try {
                const response = await fetch(`https://nominatim.openstreetmap.org/search?q=${encodeURIComponent(cityName)}&format=json&limit=1`);
                const data = await response.json();
                if (data && data.length > 0) {
                    currentLat = parseFloat(data[0].lat);
                    currentLon = parseFloat(data[0].lon);
                    qiblaAngle = calculateQiblaAngle(currentLat, currentLon);
                    locationInfo.innerHTML = `📍 ${data[0].display_name.substring(0, 40)}<br>🕋 Кибла: ${Math.round(qiblaAngle)}° от севера`;
                    statusText.innerHTML = '✅ Город найден! Направление на Киблу определено';
                    updateCompass();
                    return true;
                } else {
                    statusText.innerHTML = '❌ Город не найден. Проверьте название или используйте геолокацию';
                    return false;
                }
            } catch (err) {
                statusText.innerHTML = '❌ Ошибка поиска города';
                return false;
            }
        }
        
        // Геолокация телефона
        function useGeolocation() {
            if (navigator.geolocation) {
                statusText.innerHTML = '📍 Определение местоположения...';
                navigator.geolocation.getCurrentPosition(
                    (position) => {
                        currentLat = position.coords.latitude;
                        currentLon = position.coords.longitude;
                        qiblaAngle = calculateQiblaAngle(currentLat, currentLon);
                        locationInfo.innerHTML = `📍 Ваше местоположение (GPS)<br>Широта: ${currentLat.toFixed(4)}° | Долгота: ${currentLon.toFixed(4)}°<br>🕋 Кибла: ${Math.round(qiblaAngle)}° от севера`;
                        statusText.innerHTML = '✅ Местоположение определено!';
                        updateCompass();
                    },
                    (error) => {
                        let errorMsg = '';
                        switch(error.code) {
                            case error.PERMISSION_DENIED:
                                errorMsg = 'Доступ к геолокации запрещён. Введите город вручную';
                                break;
                            case error.POSITION_UNAVAILABLE:
                                errorMsg = 'Не удалось определить местоположение. Введите город';
                                break;
                            default:
                                errorMsg = 'Ошибка геолокации. Введите город';
                        }
                        statusText.innerHTML = `❌ ${errorMsg}`;
                    }
                );
            } else {
                statusText.innerHTML = '❌ Геолокация не поддерживается. Введите город';
            }
        }
        
        // Компас (только для телефона)
        function initCompass() {
            if (window.DeviceOrientationEvent) {
                if (typeof DeviceOrientationEvent.requestPermission === 'function') {
                    // iOS - нужен запрос
                    const iosBtn = document.createElement('button');
                    iosBtn.innerHTML = '🧭 Включить компас (iPhone)';
                    iosBtn.style.background = '#2d6a2d';
                    iosBtn.style.marginTop = '10px';
                    iosBtn.onclick = async () => {
                        try {
                            const permission = await DeviceOrientationEvent.requestPermission();
                            if (permission === 'granted') {
                                window.addEventListener('deviceorientation', handleOrientation);
                                useCompass = true;
                                statusText.innerHTML = '✅ Компас активен! Поворачивайте телефон';
                                iosBtn.remove();
                            }
                        } catch (err) {
                            statusText.innerHTML = '❌ Доступ к компасу запрещён';
                        }
                    };
                    document.querySelector('.note').before(iosBtn);
                } else {
                    // Android
                    window.addEventListener('deviceorientation', handleOrientation);
                    useCompass = true;
                    statusText.innerHTML = '✅ Компас активен! Поворачивайте телефон';
                }
            }
        }
        
        function handleOrientation(event) {
            let heading = null;
            if (event.webkitCompassHeading !== undefined) {
                heading = event.webkitCompassHeading;
            } else if (event.alpha !== undefined) {
                heading = event.alpha;
            }
            if (heading !== null) {
                currentHeading = heading;
                updateCompass();
            }
        }
        
        // Обработчики кнопок
        document.getElementById('searchCityBtn').onclick = async () => {
            const city = document.getElementById('cityInput').value.trim();
            if (!city) {
                statusText.innerHTML = '❌ Введите название города';
                return;
            }
            if (!setCityCoordinates(city)) {
                await searchCity(city);
            }
        };
        
        document.getElementById('useGeoBtn').onclick = () => {
            useGeolocation();
        };
        
        // Кнопки быстрых городов
        document.querySelectorAll('.city-preset').forEach(btn => {
            btn.onclick = () => {
                const city = btn.getAttribute('data-city');
                setCityCoordinates(city);
                document.getElementById('cityInput').value = city;
            };
        });
        
        // Enter в поле ввода
        document.getElementById('cityInput').onkeypress = (e) => {
            if (e.key === 'Enter') {
                document.getElementById('searchCityBtn').click();
            }
        };
        
        // Запуск
        initCompass();
        updateCompass();
    </script>
</body>
</html>
