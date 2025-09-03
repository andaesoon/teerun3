# teerun3
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>나만의 걸음 기록 웹앱</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
            color: #1f2937;
        }
        .container {
            max-width: 600px;
        }
        .progress-circle {
            position: relative;
            width: 150px;
            height: 150px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            font-weight: bold;
            color: #1f2937;
            background: conic-gradient(#10b981 0%, #d1d5db 0%);
            transition: background 0.5s ease-in-out;
        }
        .progress-circle::before {
            content: '';
            position: absolute;
            width: 80%;
            height: 80%;
            border-radius: 50%;
            background-color: white;
        }
        .progress-circle-inner-text {
            position: relative;
            z-index: 10;
        }
    </style>
</head>
<body class="flex items-center justify-center min-h-screen p-4">

    <!-- 모달 창 -->
    <div id="modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-gray-900 bg-opacity-50">
        <div class="bg-white p-6 rounded-2xl shadow-xl w-80 text-center">
            <p id="modal-text" class="text-gray-800 text-lg mb-4"></p>
            <button onclick="closeModal()" class="bg-green-500 text-white px-4 py-2 rounded-xl hover:bg-green-600 transition-colors">확인</button>
        </div>
    </div>

    <div class="container bg-white rounded-3xl shadow-lg p-6 w-full">
        <h1 class="text-3xl font-bold text-center mb-6">나만의 걸음 기록</h1>

        <!-- 목표 설정 및 달성률 -->
        <div class="bg-gray-100 p-6 rounded-2xl mb-6">
            <h2 class="text-xl font-bold mb-4">목표 설정 및 현황</h2>
            <div class="flex flex-col sm:flex-row items-center justify-between mb-4">
                <div class="flex items-center mb-2 sm:mb-0 w-full sm:w-1/2">
                    <label for="goal-input" class="text-gray-600 font-semibold mr-2 whitespace-nowrap">목표 걸음 수:</label>
                    <input type="number" id="goal-input" class="w-full p-2 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-green-500" placeholder="10000">
                </div>
                <button id="set-goal-btn" class="bg-blue-500 text-white px-4 py-2 rounded-xl hover:bg-blue-600 transition-colors mt-2 sm:mt-0 w-full sm:w-auto">목표 설정</button>
            </div>
            
            <div class="flex items-center justify-center relative my-6">
                <div id="goal-progress-circle" class="progress-circle" style="background: conic-gradient(#10b981 0%, #d1d5db 0%);">
                    <div class="progress-circle-inner-text">
                        <span id="progress-text">0%</span>
                        <div class="text-sm font-normal text-gray-500 text-center">달성률</div>
                    </div>
                </div>
            </div>
            
            <p class="text-center text-gray-600">오늘 걸음 수: <span id="daily-steps" class="font-bold text-lg">0</span> / 목표: <span id="goal-display" class="font-bold text-lg">0</span></p>
            <p id="achievement-status" class="text-center mt-2 text-lg font-bold"></p>
        </div>

        <!-- 걸음 수 기록 -->
        <div class="bg-gray-100 p-6 rounded-2xl mb-6">
            <h2 class="text-xl font-bold mb-4">걸음 수 기록</h2>
            <div class="flex flex-col sm:flex-row items-center space-y-2 sm:space-y-0 sm:space-x-2">
                <input type="number" id="steps-input" class="w-full p-2 border border-gray-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-green-500" placeholder="오늘 걸음 수를 입력하세요">
                <button id="record-steps-btn" class="bg-green-500 text-white px-4 py-2 rounded-xl hover:bg-green-600 transition-colors w-full sm:w-auto">기록</button>
            </div>
        </div>

        <!-- 누적 걸음 그래프 -->
        <div class="bg-gray-100 p-6 rounded-2xl mb-6">
            <h2 class="text-xl font-bold mb-4">누적 걸음 그래프</h2>
            <div class="flex justify-center space-x-2 mb-4">
                <button id="chart-daily" class="px-4 py-2 rounded-xl bg-gray-300 hover:bg-gray-400 transition-colors">일간</button>
                <button id="chart-weekly" class="px-4 py-2 rounded-xl bg-gray-300 hover:bg-gray-400 transition-colors">주간</button>
                <button id="chart-monthly" class="px-4 py-2 rounded-xl bg-gray-300 hover:bg-gray-400 transition-colors">월간</button>
            </div>
            <div class="relative w-full h-64">
                <canvas id="step-chart"></canvas>
            </div>
        </div>

        <!-- 기록 초기화 -->
        <div class="bg-gray-100 p-6 rounded-2xl">
            <h2 class="text-xl font-bold mb-4">기록 초기화</h2>
            <button id="reset-btn" class="bg-red-500 text-white px-4 py-2 rounded-xl hover:bg-red-600 transition-colors w-full">모든 기록 초기화</button>
        </div>
    </div>

    <script>
        let dailySteps = 0;
        let goal = 0;
        let stepChart;
        let walkingData = [];

        // UI 요소
        const stepsInput = document.getElementById('steps-input');
        const recordStepsBtn = document.getElementById('record-steps-btn');
        const dailyStepsEl = document.getElementById('daily-steps');
        const goalInput = document.getElementById('goal-input');
        const setGoalBtn = document.getElementById('set-goal-btn');
        const goalDisplayEl = document.getElementById('goal-display');
        const progressCircle = document.getElementById('goal-progress-circle');
        const progressText = document.getElementById('progress-text');
        const modal = document.getElementById('modal');
        const modalText = document.getElementById('modal-text');
        const achievementStatusEl = document.getElementById('achievement-status');
        const resetBtn = document.getElementById('reset-btn');

        // 메시지 모달을 표시하는 함수 (alert() 대체)
        function showModal(message) {
            modalText.textContent = message;
            modal.style.display = 'flex';
        }

        // 메시지 모달을 닫는 함수
        window.closeModal = function() {
            modal.style.display = 'none';
        }

        // Chart.js 그래프 생성 함수
        function createChart(labels, data) {
            const ctx = document.getElementById('step-chart').getContext('2d');
            if (stepChart) {
                stepChart.destroy();
            }
            stepChart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: labels,
                    datasets: [{
                        label: '걸음 수',
                        data: data,
                        backgroundColor: 'rgba(16, 185, 129, 0.8)',
                        borderColor: 'rgba(16, 185, 129, 1)',
                        borderWidth: 1
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        y: {
                            beginAtZero: true
                        }
                    }
                }
            });
        }

        // 데이터 가져와서 그래프 업데이트 (로컬 데이터 사용)
        function updateChart(timePeriod) {
            let labels = [];
            let data = [];
            let groupedData = {};

            if (timePeriod === 'daily') {
                const today = new Date().toISOString().slice(0, 10);
                const todayData = walkingData.filter(d => d.date.startsWith(today));
                labels = todayData.map(d => new Date(d.date).toLocaleTimeString('ko-KR', { hour: '2-digit', minute: '2-digit', hour12: false }));
                data = todayData.map(d => d.steps);
            } else if (timePeriod === 'weekly') {
                const oneWeekAgo = new Date();
                oneWeekAgo.setDate(oneWeekAgo.getDate() - 7);
                const filteredData = walkingData.filter(d => new Date(d.date) >= oneWeekAgo);
                
                filteredData.forEach(item => {
                    const day = new Date(item.date).toISOString().slice(0, 10);
                    if (!groupedData[day]) {
                        groupedData[day] = 0;
                    }
                    groupedData[day] += item.steps;
                });
                labels = Object.keys(groupedData).sort();
                data = labels.map(day => groupedData[day]);
            } else if (timePeriod === 'monthly') {
                const oneMonthAgo = new Date();
                oneMonthAgo.setMonth(oneMonthAgo.getMonth() - 1);
                const filteredData = walkingData.filter(d => new Date(d.date) >= oneMonthAgo);

                filteredData.forEach(item => {
                    const week = `Week ${Math.ceil(new Date(item.date).getDate() / 7)}`;
                    if (!groupedData[week]) {
                        groupedData[week] = 0;
                    }
                    groupedData[week] += item.steps;
                });
                labels = Object.keys(groupedData).sort();
                data = labels.map(week => groupedData[week]);
            }
            
            createChart(labels, data);
        }

        document.getElementById('chart-daily').addEventListener('click', () => updateChart('daily'));
        document.getElementById('chart-weekly').addEventListener('click', () => updateChart('weekly'));
        document.getElementById('chart-monthly').addEventListener('click', () => updateChart('monthly'));

        // UI 업데이트
        function updateUI() {
            dailyStepsEl.textContent = dailySteps;
            goalDisplayEl.textContent = goal;

            let percentage = 0;
            if (goal > 0) {
                percentage = Math.min((dailySteps / goal) * 100, 100);
            }
            progressText.textContent = `${Math.round(percentage)}%`;

            const color = percentage >= 100 ? '#10b981' : '#f59e0b';
            progressCircle.style.background = `conic-gradient(${color} ${percentage}%, #d1d5db ${percentage}%)`;

            if (dailySteps >= goal && goal > 0) {
                achievementStatusEl.textContent = '목표 달성 성공! 🎉';
                achievementStatusEl.className = 'text-center mt-2 text-lg font-bold text-green-600';
            } else {
                achievementStatusEl.textContent = '';
            }
        }
        
        // 데이터 저장 (localStorage)
        function saveData() {
            const dataToSave = {
                goal,
                walkingData: walkingData
            };
            localStorage.setItem('walkingApp', JSON.stringify(dataToSave));
        }

        // 데이터 불러오기 (localStorage)
        function loadData() {
            const savedData = localStorage.getItem('walkingApp');
            if (savedData) {
                const parsedData = JSON.parse(savedData);
                goal = parsedData.goal || 0;
                walkingData = parsedData.walkingData || [];
            }
        }

        // 초기 로딩 함수
        window.onload = function() {
            loadData();
            // 오늘 걸음 수 계산
            const today = new Date().toISOString().slice(0, 10);
            dailySteps = walkingData
                .filter(d => d.date.startsWith(today))
                .reduce((sum, record) => sum + record.steps, 0);
            updateChart('weekly');
            updateUI();
        };
        
        // 걸음 기록 버튼 클릭 이벤트 (로컬 데이터 사용)
        recordStepsBtn.addEventListener('click', () => {
            const steps = parseInt(stepsInput.value);
            if (isNaN(steps) || steps <= 0) {
                showModal('유효한 걸음 수를 입력하세요.');
                return;
            }
            
            // 매 기록마다 새로운 데이터 객체 추가
            walkingData.push({ date: new Date().toISOString(), steps: steps });
            
            // 일일 걸음 수 재계산
            const today = new Date().toISOString().slice(0, 10);
            dailySteps = walkingData
                .filter(d => d.date.startsWith(today))
                .reduce((sum, record) => sum + record.steps, 0);
            
            updateUI();
            updateChart('daily');
            saveData();
            showModal('걸음 수가 성공적으로 기록되었습니다!');
            stepsInput.value = '';
        });

        // 목표 설정 버튼 클릭 이벤트 (로컬 데이터 사용)
        setGoalBtn.addEventListener('click', () => {
            const newGoal = parseInt(goalInput.value);
            if (isNaN(newGoal) || newGoal <= 0) {
                showModal('유효한 목표 걸음 수를 입력하세요.');
                return;
            }
            
            goal = newGoal;
            updateUI();
            saveData();
            showModal('목표 걸음 수가 설정되었습니다!');
        });

        // 기록 초기화 버튼 클릭 이벤트
        resetBtn.addEventListener('click', () => {
            dailySteps = 0;
            goal = 0;
            walkingData = [];
            localStorage.removeItem('walkingApp');
            updateUI();
            updateChart('weekly');
            showModal('모든 기록이 초기화되었습니다.');
        });
    </script>
</body>
</html>
