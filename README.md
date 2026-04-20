<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>King'stv Fairplay Aviator - Square</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@600;800;900&display=swap');
  
    * { margin: 0; padding: 0; box-sizing: border-box; }
  
  body {
    font-family: 'Montserrat', sans-serif;
    background: #0A0E1A;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    padding: 20px;
  }
  
  .banner {
    width: 100%;
    max-width: 1080px;
    aspect-ratio: 1/1;
    background: linear-gradient(135deg, #0A0E1A 0%, #1A1F35 100%);
    border-radius: 24px;
    position: relative;
    overflow: hidden;
    border: 3px solid #FFD700;
    box-shadow: 0 0 50px rgba(255, 215, 0, 0.4);
  }
  
  .banner::before {
    content: '';
    position: absolute;
    top: -30%;
    right: -30%;
    width: 500px;
    height: 500px;
    background: radial-gradient(circle, rgba(225, 6, 0, 0.2) 0%, transparent 70%);
    border-radius: 50%;
  }
  
  .content {
    position: relative;
    z-index: 2;
    padding: 50px;
    height: 100%;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }
  
  .header {
    text-align: center;
  }
  
  .plane-icon {
    font-size: 70px;
    filter: drop-shadow(0 0 15px #FFD700);
    margin-bottom: 16px;
  }
  
  .title {
    color: #FFD700;
    font-size: 48px;
    font-weight: 900;
    line-height: 1.1;
    text-shadow: 0 0 20px rgba(255, 215, 0, 0.6);
  }
  
  .tagline {
    color: #E10600;
    font-size: 22px;
    font-weight: 600;
    margin-top: 12px;
    font-style: italic;
  }
  
  .stats-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
    margin: 30px 0;
  }
  
  .stat {
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 215, 0, 0.4);
    border-radius: 16px;
    padding: 24px 16px;
    backdrop-filter: blur(10px);
    text-align: center;
  }
  
  .stat-label {
    color: #00C851;
    font-size: 13px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-bottom: 8px;
  }
  
  .stat-value {
    color: #FFFFFF;
    font-size: 26px;
    font-weight: 800;
  }
  
  .footer {
    display: flex;
    flex-direction: column;
    gap: 16px;
    align-items: center;
  }
  
  .placeholder {
    color:
