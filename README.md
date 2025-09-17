<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>리더십 스타일 진단</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .page {
            display: none;
        }
        .page.active {
            display: block;
        }
        /* Custom Radio Button Styles */
        .radio-label {
            border: 2px solid #e2e8f0;
            padding: 0.5rem 0.75rem;
            border-radius: 9999px;
            cursor: pointer;
            transition: all 0.2s ease-in-out;
            font-weight: 500;
            min-width: 44px;
            text-align: center;
        }
        input[type="radio"]:checked + .radio-label {
            background-color: #3b82f6;
            color: white;
            border-color: #3b82f6;
        }
        input[type="radio"] {
            display: none;
        }
    </style>
</head>
<body class="bg-gray-100 flex items-center justify-center min-h-screen">

    <div class="container mx-auto p-4 md:p-8 max-w-3xl">
        <div id="app" class="bg-white rounded-2xl shadow-lg transition-all duration-500">
            
            <!-- Welcome Page -->
            <div id="page-0" class="page active p-8 md:p-12 text-center">
                <h1 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">리더십 스타일 진단</h1>
                <p class="text-gray-600 mb-8 max-w-xl mx-auto">
                    본 진단은 일, 사람, 변화 관리 측면에서 당신의 리더십 스타일을 알아보기 위한 것입니다. 
                    각 문항을 읽고 당신의 모습과 가장 가깝다고 생각되는 번호를 선택해주세요.
                </p>
                <button onclick="changePage(1)" class="bg-blue-500 text-white font-bold py-3 px-8 rounded-full hover:bg-blue-600 transition-colors duration-300 shadow-md">
                    진단 시작하기
                </button>
            </div>

            <!-- Questions Pages -->
            <div id="page-1" class="page p-6 md:p-10"></div>
            <div id="page-2" class="page p-6 md:p-10"></div>
            <div id="page-3" class="page p-6 md:p-10"></div>

            <!-- Results Page -->
            <div id="page-4" class="page p-8 md:p-12">
                <h2 class="text-3xl font-bold text-center text-gray-800 mb-8">리더십 진단 결과</h2>
                
                <div class="overflow-x-auto mb-8">
                    <table class="min-w-full bg-white border border-gray-200 rounded-lg">
                        <thead class="bg-gray-50">
                            <tr>
                                <th class="px-4 py-3 text-left text-xs font-semibold text-gray-600 uppercase tracking-wider">구분</th>
                                <th class="px-4 py-3 text-left text-xs font-semibold text-gray-600 uppercase tracking-wider">정의</th>
                                <th class="px-4 py-3 text-center text-xs font-semibold text-gray-600 uppercase tracking-wider">합계 점수</th>
                                <th class="px-4 py-3 text-center text-xs font-semibold text-gray-600 uppercase tracking-wider">문항수</th>
                                <th class="px-4 py-3 text-center text-xs font-semibold text-gray-600 uppercase tracking-wider">평균 점수</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-gray-200">
                            <tr>
                                <td class="px-4 py-3 whitespace-nowrap font-medium text-gray-800">과업주도 리더십</td>
                                <td class="px-4 py-3 text-sm text-gray-600">팀의 목적을 달성하기 위해 수행해야 할 과업을 규정하고 달성을 추진함.</td>
                                <td id="task-sum" class="px-4 py-3 text-center font-bold text-lg text-blue-600"></td>
                                <td id="task-count" class="px-4 py-3 text-center font-bold text-lg text-blue-600"></td>
                                <td id="task-avg" class="px-4 py-3 text-center font-bold text-lg text-blue-600"></td>
                            </tr>
                            <tr>
                                <td class="px-4 py-3 whitespace-nowrap font-medium text-gray-800">관계주도 리더십</td>
                                <td class="px-4 py-3 text-sm text-gray-600">팀내 구성원들이 하나로 뭉쳐 상호 협력할 수 있도록 긍정적 관계의 형성을 유도함.</td>
                                <td id="relation-sum" class="px-4 py-3 text-center font-bold text-lg text-blue-600"></td>
                                <td id="relation-count" class="px-4 py-3 text-center font-bold text-lg text-blue-600"></td>
                                <td id="relation-avg" class="px-4 py-3 text-center font-bold text-lg text-blue-600"></td>
                            </tr>
                            <tr>
                                <td class="px-4 py-3 whitespace-nowrap font-medium text-gray-800">변화주도 리더십</td>
                                <td class="px-4 py-3 text-sm text-gray-600">외부 상황의 변화에 대응하기 위해 필요한 팀의 변화를 계획하고 추진함.</td>
                                <td id="change-sum" class="px-4 py-3 text-center font-bold text-lg text-blue-600"></td>
                                <td id="change-count" class="px-4 py-3 text-center font-bold text-lg text-blue-600"></td>
                                <td id="change-avg" class="px-4 py-3 text-center font-bold text-lg text-blue-600"></td>
                            </tr>
                        </tbody>
                    </table>
                </div>

                <div class="w-full h-80 md:h-96 mx-auto">
                    <canvas id="resultChart"></canvas>
                </div>

                 <div class="mt-10 text-center">
                    <button onclick="restart()" class="bg-gray-500 text-white font-bold py-3 px-8 rounded-full hover:bg-gray-600 transition-colors duration-300 shadow-md">
                        다시하기
                    </button>
                </div>
            </div>

            <!-- Navigation -->
            <div id="navigation" class="p-6 bg-gray-50 rounded-b-2xl border-t border-gray-200" style="display: none;">
                <div class="flex justify-between items-center">
                    <button id="prevBtn" onclick="prevPage()" class="bg-gray-200 text-gray-700 font-bold py-2 px-6 rounded-full hover:bg-gray-300 transition-colors">이전</button>
                    <div class="text-sm text-gray-500"><span id="currentPage"></span> / <span id="totalPages"></span></div>
                    <button id="nextBtn" onclick="nextPage()" class="bg-blue-500 text-white font-bold py-2 px-6 rounded-full hover:bg-blue-600 transition-colors">다음</button>
                    <button id="resultBtn" style="display:none;" onclick="showResult()" class="bg-green-500 text-white font-bold py-2 px-6 rounded-full hover:bg-green-600 transition-colors">결과 보기</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        const questions = [
            // 과업주도 리더십 (1-12)
            { no: 1, text: "업무 처리에 필요한 의사결정을 올바르고 신속하게 한다.", category: 'task' },
            { no: 2, text: "업무 수행을 위한 효과적인 실행 계획을 수립한다.", category: 'task' },
            { no: 3, text: "필요한 정보를 체계적으로 수집하고 분석한다.", category: 'task' },
            { no: 4, text: "자신의 업무에서 추구할 성과가 무엇인지 분명히 인식하고 있고, 이에 따라 달성 목표를 설정한다.", category: 'task' },
            { no: 5, text: "업무 상황에서 문제가 무엇인지 포착해 내고 그 문제를 해결하기 위해 자발적으로 노력한다.", category: 'task' },
            { no: 6, text: "여러 가지 업무를 동시에 처리해야 하는 경우 우선순위를 설정하여 체계적으로 처리해 나간다.", category: 'task' },
            { no: 7, text: "업무를 담당자들에게 효과적으로 할당하고 분명하게 지시한다.", category: 'task' },
            { no: 8, text: "계획이 제대로 수행되도록 과정을 적절히 모니터링 한다.", category: 'task' },
            { no: 9, text: "정해진 목표를 달성하고 과업을 완수하기 위해 끝까지 노력하고 마무리한다.", category: 'task' },
            { no: 10, text: "업무가 완료된 후 그 결과에 대해 검토 분석한다.", category: 'task' },
            { no: 11, text: "관련 자료들을 체계적으로 정리 유지한다.", category: 'task' },
            { no: 12, text: "업무 수행에 필요한 지식과 스킬을 향상하기 위해 끊임없이 노력한다.", category: 'task' },
            // 관계주도 리더십 (13-22)
            { no: 13, text: "상대방을 배려하고 존중한다.", category: 'relation' },
            { no: 14, text: "효과적인 커뮤니케이션을 통해 상대방의 의견을 잘 파악하고 자신의 의견을 잘 설득한다.", category: 'relation' },
            { no: 15, text: "직원들의 업무 의욕을 높이기 위해 노력한다.", category: 'relation' },
            { no: 16, text: "팀으로 활동해야 하는 경우 팀워크를 잘 조성한다.", category: 'relation' },
            { no: 17, text: "갈등이 발생하는 경우 효과적으로 해결한다.", category: 'relation' },
            { no: 18, text: "업무 수행에 필요한 능력을 키워주기 위해 코칭을 효과적으로 한다.", category: 'relation' },
            { no: 19, text: "상사에 대해 적절한 팔로워십을 발휘한다.", category: 'relation' },
            { no: 20, text: "업무가 잘 수행되도록 필요한 협력과 지원을 제공한다.", category: 'relation' },
            { no: 21, text: "필요한 경우 타인(타부문)의 협력을 구하고 이끌어 낸다.", category: 'relation' },
            { no: 22, text: "다양한 분야에 대해 인적 네트워크를 확대하기 위해 계속 노력한다.", category: 'relation' },
            // 변화주도 리더십 (23-28)
            { no: 23, text: "성과 향상을 위해 프로세스에 대한 개선과 새로운 혁신을 적극적으로 추구한다.", category: 'change' },
            { no: 24, text: "장기적으로 추구할 비전을 구체적으로 가지고 있다.", category: 'change' },
            { no: 25, text: "조직 성과에 영향을 미치는 외부 환경 변화를 빨리 파악하기 위해 노력한다.", category: 'change' },
            { no: 26, text: "변화를 추진할 경우 예상되는 장애를 잘 파악하고 대처한다.", category: 'change' },
            { no: 27, text: "사람들이 변화를 적극적으로 추진하도록 하기 위한 풍토와 여건을 조성한다.", category: 'change' },
            { no: 28, text: "새로운 변화를 적극적으로 받아들이고 자기변화를 추구한다.", category: 'change' }
        ];

        const answers = {};
        let currentPageIndex = 0;
        const totalPages = 3;

        function renderQuestions() {
            const page1Container = document.getElementById('page-1');
            const page2Container = document.getElementById('page-2');
            const page3Container = document.getElementById('page-3');
            
            page1Container.innerHTML = `<h2 class="text-2xl font-bold text-center mb-6 text-gray-700">과업주도 리더십 (일 관리)</h2>`;
            page2Container.innerHTML = `<h2 class="text-2xl font-bold text-center mb-6 text-gray-700">관계주도 리더십 (사람 관리)</h2>`;
            page3Container.innerHTML = `<h2 class="text-2xl font-bold text-center mb-6 text-gray-700">변화주도 리더십 (변화 관리)</h2>`;

            const scaleLabels = ["전혀 그렇지 않다", "아니다", "보통", "그렇다", "매우 그렇다"];

            questions.forEach(q => {
                let questionHTML = `
                    <div class="mb-8 p-5 border border-gray-200 rounded-lg">
                        <p class="font-semibold text-gray-800 mb-4">${q.no}. ${q.text}</p>
                        <div class="flex justify-center space-x-2 md:space-x-4">
                `;
                for (let i = 1; i <= 5; i++) {
                    questionHTML += `
                        <div>
                            <input type="radio" id="q${q.no}_${i}" name="q${q.no}" value="${i}" onchange="handleAnswerChange(${q.no}, ${i})">
                            <label for="q${q.no}_${i}" class="radio-label">${i}</label>
                        </div>
                    `;
                }
                questionHTML += `</div><p class="flex justify-center text-xs text-gray-500 mt-2 space-x-1 md:space-x-2"><span class="w-11 text-center">1점</span><span class="w-11 text-center">2점</span><span class="w-11 text-center">3점</span><span class="w-11 text-center">4점</span><span class="w-11 text-center">5점</span></p></div>`;

                if (q.category === 'task') page1Container.innerHTML += questionHTML;
                else if (q.category === 'relation') page2Container.innerHTML += questionHTML;
                else if (q.category === 'change') page3Container.innerHTML += questionHTML;
            });
        }
        
        function handleAnswerChange(questionNo, value) {
            answers[questionNo] = value;
        }

        function changePage(pageIndex) {
            const pages = document.querySelectorAll('.page');
            pages.forEach(p => p.classList.remove('active'));
            document.getElementById(`page-${pageIndex}`).classList.add('active');
            currentPageIndex = pageIndex;
            
            const navigation = document.getElementById('navigation');
            if (pageIndex > 0 && pageIndex <= totalPages) {
                navigation.style.display = 'block';
                updateNavigation();
            } else {
                navigation.style.display = 'none';
            }
        }

        function updateNavigation() {
            document.getElementById('currentPage').textContent = currentPageIndex;
            document.getElementById('totalPages').textContent = totalPages;
            
            document.getElementById('prevBtn').style.visibility = currentPageIndex === 1 ? 'hidden' : 'visible';
            document.getElementById('nextBtn').style.display = currentPageIndex === totalPages ? 'none' : 'block';
            document.getElementById('resultBtn').style.display = currentPageIndex === totalPages ? 'block' : 'none';
        }

        function nextPage() {
            if (currentPageIndex < totalPages) {
                changePage(currentPageIndex + 1);
            }
        }

        function prevPage() {
            if (currentPageIndex > 1) {
                changePage(currentPageIndex - 1);
            }
        }
        
        function restart() {
            Object.keys(answers).forEach(key => delete answers[key]);
            const radioButtons = document.querySelectorAll('input[type="radio"]');
            radioButtons.forEach(radio => radio.checked = false);
            changePage(0);
            if(window.resultChartInstance) {
                window.resultChartInstance.destroy();
            }
        }

        function showResult() {
            // Check if all questions are answered
            if (Object.keys(answers).length !== questions.length) {
                const alertBox = document.createElement('div');
                alertBox.className = 'fixed top-0 left-0 w-full h-full bg-black bg-opacity-50 flex items-center justify-center z-50';
                alertBox.innerHTML = `
                    <div class="bg-white p-8 rounded-lg shadow-lg text-center">
                        <p class="text-lg font-semibold mb-4">모든 문항에 답변해주세요.</p>
                        <button onclick="this.parentElement.parentElement.remove()" class="bg-blue-500 text-white px-6 py-2 rounded-full">확인</button>
                    </div>
                `;
                document.body.appendChild(alertBox);
                return;
            }

            const scores = {
                task: { sum: 0, count: 0 },
                relation: { sum: 0, count: 0 },
                change: { sum: 0, count: 0 }
            };

            questions.forEach(q => {
                scores[q.category].sum += answers[q.no];
                scores[q.category].count++;
            });

            const avgTask = (scores.task.sum / scores.task.count).toFixed(2);
            const avgRelation = (scores.relation.sum / scores.relation.count).toFixed(2);
            const avgChange = (scores.change.sum / scores.change.count).toFixed(2);

            document.getElementById('task-sum').textContent = scores.task.sum;
            document.getElementById('task-count').textContent = scores.task.count;
            document.getElementById('task-avg').textContent = avgTask;
            
            document.getElementById('relation-sum').textContent = scores.relation.sum;
            document.getElementById('relation-count').textContent = scores.relation.count;
            document.getElementById('relation-avg').textContent = avgRelation;

            document.getElementById('change-sum').textContent = scores.change.sum;
            document.getElementById('change-count').textContent = scores.change.count;
            document.getElementById('change-avg').textContent = avgChange;
            
            changePage(4);
            renderChart(avgTask, avgRelation, avgChange);
        }

        function renderChart(avgTask, avgRelation, avgChange) {
            const ctx = document.getElementById('resultChart').getContext('2d');
            
            if(window.resultChartInstance) {
                window.resultChartInstance.destroy();
            }

            window.resultChartInstance = new Chart(ctx, {
                type: 'radar',
                data: {
                    labels: ['과업주도 리더십', '관계주도 리더십', '변화주도 리더십'],
                    datasets: [{
                        label: '나의 리더십 스타일',
                        data: [avgTask, avgRelation, avgChange],
                        backgroundColor: 'rgba(59, 130, 246, 0.2)',
                        borderColor: 'rgba(59, 130, 246, 1)',
                        borderWidth: 2,
                        pointBackgroundColor: 'rgba(59, 130, 246, 1)',
                        pointBorderColor: '#fff',
                        pointHoverBackgroundColor: '#fff',
                        pointHoverBorderColor: 'rgba(59, 130, 246, 1)'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        r: {
                            angleLines: {
                                display: true
                            },
                            suggestedMin: 0,
                            suggestedMax: 5,
                            pointLabels: {
                                font: {
                                    size: 14,
                                    weight: 'bold'
                                }
                            },
                            ticks: {
                                stepSize: 1
                            }
                        }
                    },
                    plugins: {
                        legend: {
                            position: 'top',
                        },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    let label = context.dataset.label || '';
                                    if (label) {
                                        label += ': ';
                                    }
                                    if (context.parsed.r !== null) {
                                        label += context.parsed.r.toFixed(2);
                                    }
                                    return label;
                                }
                            }
                        }
                    }
                }
            });
        }
        
        // Initial render
        renderQuestions();
    </script>

</body>
</html>


