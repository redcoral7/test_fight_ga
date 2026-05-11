<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>1대1 격투 게임 프로토타입</title>
    <style>
        body { margin: 0; background: #222; display: flex; flex-direction: column; align-items: center; color: white; font-family: sans-serif; }
        canvas { background: #333; border: 4px solid #555; margin-top: 20px; box-shadow: 0 0 20px rgba(0,0,0,0.5); }
        .ui { margin-top: 10px; text-align: center; }
        .controls { font-size: 0.9em; color: #aaa; margin-top: 5px; }
    </style>
</head>
<body>

    <div class="ui">
        <h2>FIGHTER JS</h2>
        <div id="status">상태: 전투 대기 중</div>
        <div class="controls">이동: 방향키 | 공격: Z | 방어: X | 회피: C</div>
    </div>
    <canvas id="gameCanvas" width="800" height="400"></canvas>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const statusEl = document.getElementById('status');

// 게임 설정
const config = {
    gravity: 0.8,
    groundY: 350,
    playerSpeed: 5,
    attackRange: 60,
    comboWindow: 500 // 0.5초 안에 다시 누르면 콤보
};

// 플레이어 객체
class Player {
    constructor(x, color, isPlayer1) {
        this.x = x;
        this.y = config.groundY - 100;
        this.width = 50;
        this.height = 100;
        this.color = color;
        this.hp = 100;
        this.isPlayer1 = isPlayer1;
        
        this.state = 'idle'; // idle, attacking, defending, evading, hit
        this.comboCount = 0;
        this.lastAttackTime = 0;
        this.isInvincible = false;
    }

    draw() {
        // 캐릭터 본체
        ctx.fillStyle = this.state === 'defending' ? '#aaa' : (this.state === 'evading' ? 'rgba(255,255,255,0.5)' : this.color);
        if (this.state === 'hit') ctx.fillStyle = 'red';
        ctx.fillRect(this.x, this.y, this.width, this.height);

        // HP 바
        const hpBarWidth = 150;
        const hpX = this.isPlayer1 ? 20 : canvas.width - 170;
        ctx.fillStyle = '#555';
        ctx.fillRect(hpX, 20, hpBarWidth, 20);
        ctx.fillStyle = this.hp > 30 ? '#4CAF50' : '#f44336';
        ctx.fillRect(hpX, 20, (this.hp / 100) * hpBarWidth, 20);
        
        // 콤보 표시
        if (this.comboCount > 0) {
            ctx.fillStyle = "yellow";
            ctx.font = "20px Arial";
            ctx.fillText(`${this.comboCount} COMBO!`, this.x, this.y - 10);
        }
    }

    attack(target) {
        if (this.state !== 'idle') return;

        const now = Date.now();
        if (now - this.lastAttackTime < config.comboWindow) {
            this.comboCount++;
        } else {
            this.comboCount = 1;
        }

        this.state = 'attacking';
        this.lastAttackTime = now;

        // 피격 판정
        const dist = Math.abs((this.x + this.width/2) - (target.x + target.width/2));
        if (dist < config.attackRange + 20) {
            this.processHit(target);
        }

        setTimeout(() => { if(this.state === 'attacking') this.state = 'idle'; }, 200);
    }

    processHit(target) {
        if (target.state === 'evading') {
            statusEl.innerText = "상대가 회피했습니다!";
            return;
        }

        if (target.state === 'defending') {
            // 반격 로직 (Counter Attack)
            statusEl.innerText = "방어 성공! 반격 시퀀스 발동!";
            this.hp -= 5; // 공격자가 오히려 데미지
            this.state = 'hit';
            setTimeout(() => this.state = 'idle', 200);
            return;
        }

        // 일반 타격
        const damage = 5 + (this.comboCount * 2);
        target.hp -= damage;
        target.state = 'hit';
        statusEl.innerText = `${this.comboCount} 콤보 적중! (데미지: ${damage})`;
        setTimeout(() => { if(target.hp > 0) target.state = 'idle'; }, 200);
    }

    defend() {
        if (this.state === 'idle') {
            this.state = 'defending';
            setTimeout(() => { if(this.state === 'defending') this.state = 'idle'; }, 500);
        }
    }

    evade() {
        if (this.state === 'idle') {
            this.state = 'evading';
            const dir = this.isPlayer1 ? -1 : 1;
            this.x += dir * 60; // 뒤로 회피
            setTimeout(() => { this.state = 'idle'; }, 300);
        }
    }
}

// 초기화
const p1 = new Player(100, '#3498db', true);
const p2 = new Player(650, '#e74c3c', false);
const keys = {};

window.addEventListener('keydown', e => {
    keys[e.code] = true;
    if (e.code === 'KeyZ') p1.attack(p2);
    if (e.code === 'KeyX') p1.defend();
    if (e.code === 'KeyC') p1.evade();
});
window.addEventListener('keyup', e => keys[e.code] = false);

function update() {
    // P1 이동
    if (keys['ArrowLeft'] && p1.x > 0) p1.x -= config.playerSpeed;
    if (keys['ArrowRight'] && p1.x < p2.x - p1.width) p1.x += config.playerSpeed;

    // 간단한 AI (P2)
    if (Math.abs(p1.x - p2.x) > 80) {
        p2.x += (p1.x < p2.x) ? -2 : 2;
    } else if (Math.random() < 0.02) {
        p2.attack(p1);
    }

    if (p1.hp <= 0 || p2.hp <= 0) {
        statusEl.innerText = p1.hp <= 0 ? "GAME OVER - P2 WIN" : "VICTORY - P1 WIN";
        return;
    }

    draw();
    requestAnimationFrame(update);
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    
    // 바닥
    ctx.fillStyle = '#444';
    ctx.fillRect(0, config.groundY, canvas.width, 50);

    p1.draw();
    p2.draw();
}

update();
</script>
</body>
</html>
