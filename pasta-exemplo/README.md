<!doctype html>
<html lang="pt-BR">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Smart Home Automation</title>
  <script src="/_sdk/data_sdk.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      height: 100%;
      overflow: hidden;
    }
    
    html {
      height: 100%;
      overflow: hidden;
    }
    
    #app {
      height: 100%;
      width: 100%;
      overflow: auto;
    }
    
    .fade-in {
      animation: fadeIn 0.4s ease-in;
    }
    
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    
    .device-card {
      transition: all 0.3s ease;
    }
    
    .device-card:hover {
      transform: translateY(-4px);
    }
    
    .toggle-switch {
      transition: all 0.3s ease;
    }
    
    .toast {
      animation: slideIn 0.3s ease-out;
    }
    
    @keyframes slideIn {
      from {
        transform: translateY(-100%);
        opacity: 0;
      }
      to {
        transform: translateY(0);
        opacity: 1;
      }
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
 </head>
 <body>
  <div id="app"></div>
  <script>
    const defaultConfig = {
      background_color: "#0f172a",
      surface_color: "#1e293b",
      text_color: "#f1f5f9",
      primary_action_color: "#3b82f6",
      secondary_action_color: "#64748b",
      font_family: "system-ui",
      font_size: 16,
      app_title: "Smart Home",
      welcome_message: "Bem-vindo ao seu sistema de automação",
      login_button_text: "Entrar"
    };

    let config = { ...defaultConfig };
    let devices = [];
    let currentUser = null;
    let isDarkMode = true;

    const dataHandler = {
      onDataChanged(data) {
        devices = data;
        if (currentUser) {
          renderDevicesList();
        }
      }
    };

    async function initApp() {
      const initResult = await window.dataSdk.init(dataHandler);
      if (!initResult.isOk) {
        showToast("Erro ao inicializar o sistema", "error");
        return;
      }

      await window.elementSdk.init({
        defaultConfig,
        onConfigChange: async (newConfig) => {
          config = { ...defaultConfig, ...newConfig };
          if (currentUser) {
            renderDashboard();
          } else {
            renderLogin();
          }
        },
        mapToCapabilities: (cfg) => ({
          recolorables: [
            {
              get: () => cfg.background_color || defaultConfig.background_color,
              set: (value) => {
                cfg.background_color = value;
                window.elementSdk.setConfig({ background_color: value });
              }
            },
            {
              get: () => cfg.surface_color || defaultConfig.surface_color,
              set: (value) => {
                cfg.surface_color = value;
                window.elementSdk.setConfig({ surface_color: value });
              }
            },
            {
              get: () => cfg.text_color || defaultConfig.text_color,
              set: (value) => {
                cfg.text_color = value;
                window.elementSdk.setConfig({ text_color: value });
              }
            },
            {
              get: () => cfg.primary_action_color || defaultConfig.primary_action_color,
              set: (value) => {
                cfg.primary_action_color = value;
                window.elementSdk.setConfig({ primary_action_color: value });
              }
            },
            {
              get: () => cfg.secondary_action_color || defaultConfig.secondary_action_color,
              set: (value) => {
                cfg.secondary_action_color = value;
                window.elementSdk.setConfig({ secondary_action_color: value });
              }
            }
          ],
          borderables: [],
          fontEditable: {
            get: () => cfg.font_family || defaultConfig.font_family,
            set: (value) => {
              cfg.font_family = value;
              window.elementSdk.setConfig({ font_family: value });
            }
          },
          fontSizeable: {
            get: () => cfg.font_size || defaultConfig.font_size,
            set: (value) => {
              cfg.font_size = value;
              window.elementSdk.setConfig({ font_size: value });
            }
          }
        }),
        mapToEditPanelValues: (cfg) => new Map([
          ["app_title", cfg.app_title || defaultConfig.app_title],
          ["welcome_message", cfg.welcome_message || defaultConfig.welcome_message],
          ["login_button_text", cfg.login_button_text || defaultConfig.login_button_text]
        ])
      });

      renderLogin();
    }

    function renderLogin() {
      const app = document.getElementById('app');
      const baseSize = config.font_size || defaultConfig.font_size;
      const fontFamily = config.font_family || defaultConfig.font_family;
      const bgColor = isDarkMode ? (config.background_color || defaultConfig.background_color) : '#f1f5f9';
      const surfaceColor = isDarkMode ? (config.surface_color || defaultConfig.surface_color) : '#ffffff';
      const textColor = isDarkMode ? (config.text_color || defaultConfig.text_color) : '#0f172a';
      const primaryColor = config.primary_action_color || defaultConfig.primary_action_color;
      
      app.innerHTML = `
        <div class="fade-in" style="background: ${bgColor}; font-family: ${fontFamily}, -apple-system, sans-serif; height: 100%; width: 100%; display: flex; align-items: center; justify-content: center; padding: 20px;">
          <div style="width: 100%; max-width: 28rem;">
            <div style="background: ${surfaceColor}; border: 1px solid ${isDarkMode ? '#334155' : '#e2e8f0'}; border-radius: 28px; padding: 40px; box-shadow: 0 20px 50px rgba(0,0,0,0.2);">
              <div style="text-align: center; margin-bottom: 32px;">
                <div style="width: 80px; height: 80px; margin: 0 auto 20px; border-radius: 20px; background: linear-gradient(135deg, ${primaryColor} 0%, ${primaryColor}dd 100%); display: flex; align-items: center; justify-content: center; box-shadow: 0 8px 24px ${primaryColor}40;">
                  <svg width="48" height="48" viewBox="0 0 48 48" fill="none">
                    <path d="M24 10L12 20V38H20V28H28V38H36V20L24 10Z" fill="white" stroke="white" stroke-width="1.5" stroke-linejoin="round"/>
                  </svg>
                </div>
                <h1 style="font-size: ${baseSize * 2.2}px; font-weight: 700; color: ${textColor}; margin-bottom: 8px;">${config.app_title || defaultConfig.app_title}</h1>
                <p style="font-size: ${baseSize}px; color: ${textColor}; opacity: 0.65;">${config.welcome_message || defaultConfig.welcome_message}</p>
              </div>
              
              <form id="loginForm" style="display: flex; flex-direction: column; gap: 20px;">
                <div>
                  <label for="username" style="display: block; font-size: ${baseSize * 0.88}px; font-weight: 600; color: ${textColor}; margin-bottom: 8px;">Usuário</label>
                  <input 
                    type="text" 
                    id="username" 
                    required
                    placeholder="Digite seu usuário"
                    style="width: 100%; padding: 14px 16px; border-radius: 12px; border: 2px solid ${isDarkMode ? '#334155' : '#e2e8f0'}; background: ${isDarkMode ? '#0f172a' : '#ffffff'}; color: ${textColor}; font-size: ${baseSize}px; font-family: ${fontFamily}, -apple-system, sans-serif;"
                  />
                </div>
                
                <div>
                  <label for="password" style="display: block; font-size: ${baseSize * 0.88}px; font-weight: 600; color: ${textColor}; margin-bottom: 8px;">Senha</label>
                  <input 
                    type="password" 
                    id="password" 
                    required
                    placeholder="Digite sua senha"
                    style="width: 100%; padding: 14px 16px; border-radius: 12px; border: 2px solid ${isDarkMode ? '#334155' : '#e2e8f0'}; background: ${isDarkMode ? '#0f172a' : '#ffffff'}; color: ${textColor}; font-size: ${baseSize}px; font-family: ${fontFamily}, -apple-system, sans-serif;"
                  />
                </div>

                <button 
                  type="submit"
                  style="width: 100%; padding: 16px; border-radius: 14px; background: ${primaryColor}; color: white; font-weight: 600; font-size: ${baseSize}px; border: none; cursor: pointer; font-family: ${fontFamily}, -apple-system, sans-serif; margin-top: 8px; box-shadow: 0 4px 12px ${primaryColor}40; transition: all 0.2s ease;"
                >
                  ${config.login_button_text || defaultConfig.login_button_text}
                </button>
              </form>
            </div>
          </div>
        </div>
      `;

      document.getElementById('loginForm').addEventListener('submit', handleLogin);
    }

    function handleLogin(e) {
      e.preventDefault();
      const username = document.getElementById('username').value;
      const password = document.getElementById('password').value;

      if (username && password) {
        currentUser = { username };
        showToast("Login realizado com sucesso!", "success");
        renderDashboard();
      }
    }

    function renderDashboard() {
      const app = document.getElementById('app');
      const baseSize = config.font_size || defaultConfig.font_size;
      const fontFamily = config.font_family || defaultConfig.font_family;
      const bgColor = isDarkMode ? (config.background_color || defaultConfig.background_color) : '#f8fafc';
      const surfaceColor = isDarkMode ? (config.surface_color || defaultConfig.surface_color) : '#ffffff';
      const textColor = isDarkMode ? (config.text_color || defaultConfig.text_color) : '#0f172a';
      const primaryColor = config.primary_action_color || defaultConfig.primary_action_color;
      const secondaryColor = config.secondary_action_color || defaultConfig.secondary_action_color;

      const rooms = [...new Set(devices.map(d => d.room))];
      const deviceCount = devices.length;
      const activeCount = devices.filter(d => d.status).length;

      app.innerHTML = `
        <div class="fade-in" style="background: ${bgColor}; font-family: ${fontFamily}, -apple-system, sans-serif; height: 100%; width: 100%; display: flex; flex-direction: column; overflow: hidden;">
          <div id="toast-container" style="position: fixed; top: 20px; right: 20px; z-index: 1000;"></div>
          
          <header style="background: ${surfaceColor}; border-bottom: 1px solid ${isDarkMode ? '#1e293b' : '#e2e8f0'}; padding: 20px 24px; flex-shrink: 0; box-shadow: 0 1px 3px rgba(0,0,0,0.05);">
            <div style="max-width: 1400px; margin: 0 auto; display: flex; align-items: center; justify-content: space-between; gap: 16px;">
              <div style="display: flex; align-items: center; gap: 12px; min-width: 0; flex: 1;">
                <div style="width: 48px; height: 48px; border-radius: 14px; background: linear-gradient(135deg, ${primaryColor} 0%, ${primaryColor}cc 100%); display: flex; align-items: center; justify-content: center; box-shadow: 0 4px 20px ${primaryColor}35; flex-shrink: 0;">
                  <svg width="28" height="28" viewBox="0 0 48 48" fill="none">
                    <path d="M24 10L12 20V38H20V28H28V38H36V20L24 10Z" fill="white" stroke="white" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/>
                  </svg>
                </div>
                <div style="min-width: 0; flex: 1;">
                  <h1 style="font-size: ${baseSize * 1.4}px; font-weight: 800; color: ${textColor}; letter-spacing: -0.5px; line-height: 1.2; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">${config.app_title || defaultConfig.app_title}</h1>
                  <p style="font-size: ${baseSize * 0.88}px; color: ${textColor}; opacity: 0.6; margin-top: 4px; line-height: 1; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">Bem-vindo, ${currentUser.username}</p>
                </div>
              </div>
              
              <div style="display: flex; align-items: center; gap: 10px; flex-shrink: 0;">
                <button 
                  id="themeToggle"
                  style="padding: 0; border-radius: 12px; background: ${isDarkMode ? '#1e293b' : '#f1f5f9'}; border: none; cursor: pointer; transition: all 0.2s ease; width: 44px; height: 44px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;"
                >
                  <span style="font-size: 20px;">${isDarkMode ? '🌙' : '☀️'}</span>
                </button>
                
                <button 
                  id="logoutBtn"
                  style="padding: 10px 20px; border-radius: 12px; background: ${secondaryColor}; color: white; font-weight: 600; font-size: ${baseSize * 0.9}px; border: none; cursor: pointer; font-family: ${fontFamily}, -apple-system, sans-serif; transition: all 0.2s ease; flex-shrink: 0;"
                >
                  Sair
                </button>
              </div>
            </div>
          </header>

          <main style="flex: 1; overflow-y: auto; overflow-x: hidden;">
            <div style="padding: 32px 24px; max-width: 1400px; margin: 0 auto;">
              
              <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; margin-bottom: 32px;">
                <div style="background: ${surfaceColor}; border: 1px solid ${isDarkMode ? '#1e293b' : '#e2e8f0'}; box-shadow: 0 4px 12px rgba(0,0,0,0.03); border-radius: 20px; padding: 24px;">
                  <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 12px;">
                    <div style="width: 40px; height: 40px; border-radius: 10px; background: ${primaryColor}15; display: flex; align-items: center; justify-content: center;">
                      <span style="font-size: 20px;">📱</span>
                    </div>
                    <div style="font-size: ${baseSize * 0.82}px; color: ${textColor}; opacity: 0.65; font-weight: 600; text-transform: uppercase; letter-spacing: 0.5px;">Dispositivos</div>
                  </div>
                  <div style="font-size: ${baseSize * 2}px; font-weight: 800; color: ${primaryColor};">${deviceCount}</div>
                </div>
                
                <div style="background: ${surfaceColor}; border: 1px solid ${isDarkMode ? '#1e293b' : '#e2e8f0'}; box-shadow: 0 4px 12px rgba(0,0,0,0.03); border-radius: 20px; padding: 24px;">
                  <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 12px;">
                    <div style="width: 40px; height: 40px; border-radius: 10px; background: #10b98115; display: flex; align-items: center; justify-content: center;">
                      <span style="font-size: 20px;">✅</span>
                    </div>
                    <div style="font-size: ${baseSize * 0.82}px; color: ${textColor}; opacity: 0.65; font-weight: 600; text-transform: uppercase; letter-spacing: 0.5px;">Ativos</div>
                  </div>
                  <div style="font-size: ${baseSize * 2}px; font-weight: 800; color: #10b981;">${activeCount}</div>
                </div>
                
                <div style="background: ${surfaceColor}; border: 1px solid ${isDarkMode ? '#1e293b' : '#e2e8f0'}; box-shadow: 0 4px 12px rgba(0,0,0,0.03); border-radius: 20px; padding: 24px;">
                  <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 12px;">
                    <div style="width: 40px; height: 40px; border-radius: 10px; background: ${primaryColor}15; display: flex; align-items: center; justify-content: center;">
                      <span style="font-size: 20px;">🏠</span>
                    </div>
                    <div style="font-size: ${baseSize * 0.82}px; color: ${textColor}; opacity: 0.65; font-weight: 600; text-transform: uppercase; letter-spacing: 0.5px;">Cômodos</div>
                  </div>
                  <div style="font-size: ${baseSize * 2}px; font-weight: 800; color: ${primaryColor};">${rooms.length}</div>
                </div>
              </div>

              <div style="background: ${surfaceColor}; border: 1px solid ${isDarkMode ? '#1e293b' : '#e2e8f0'}; border-radius: 20px; padding: 24px; box-shadow: 0 4px 12px rgba(0,0,0,0.03);">
                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; flex-wrap: wrap; gap: 16px;">
                  <h2 style="font-size: ${baseSize * 1.5}px; font-weight: 800; color: ${textColor}; letter-spacing: -0.5px;">Meus Dispositivos</h2>
                  <button 
                    id="addDeviceBtn"
                    style="padding: 12px 24px; border-radius: 14px; background: ${primaryColor}; color: white; font-weight: 700; font-size: ${baseSize}px; border: none; cursor: pointer; font-family: ${fontFamily}, -apple-system, sans-serif; box-shadow: 0 4px 16px ${primaryColor}40; transition: all 0.2s ease; white-space: nowrap; flex-shrink: 0;"
                  >
                    ➕ Adicionar Dispositivo
                  </button>
                </div>
                
                <div id="devicesList" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 20px;"></div>
              </div>
            </div>
          </main>

          <div id="modal" style="display: none; position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.6); backdrop-filter: blur(4px); z-index: 999; align-items: center; justify-content: center; padding: 20px;">
            <div style="background: ${surfaceColor}; border-radius: 24px; padding: 32px; width: 100%; max-width: 32rem; max-height: 90%; overflow-y: auto; box-shadow: 0 20px 60px rgba(0,0,0,0.3);">
              <h3 style="font-size: ${baseSize * 1.5}px; font-weight: 800; color: ${textColor}; margin-bottom: 24px; letter-spacing: -0.5px;">Novo Dispositivo</h3>
              
              <form id="deviceForm" style="display: flex; flex-direction: column; gap: 20px;">
                <div>
                  <label for="deviceName" style="display: block; font-size: ${baseSize * 0.9}px; font-weight: 600; color: ${textColor}; margin-bottom: 8px;">Nome do Dispositivo</label>
                  <input 
                    type="text" 
                    id="deviceName" 
                    required
                    placeholder="Ex: Luz da Sala"
                    style="width: 100%; padding: 14px 16px; border-radius: 12px; border: 2px solid ${isDarkMode ? '#1e293b' : '#e2e8f0'}; background: ${isDarkMode ? '#0f172a' : '#f8fafc'}; color: ${textColor}; font-size: ${baseSize}px; font-family: ${fontFamily}, -apple-system, sans-serif;"
                  />
                </div>
                
                <div>
                  <label for="deviceType" style="display: block; font-size: ${baseSize * 0.9}px; font-weight: 600; color: ${textColor}; margin-bottom: 8px;">Tipo de Dispositivo</label>
                  <select 
                    id="deviceType" 
                    required
                    style="width: 100%; padding: 14px 16px; border-radius: 12px; border: 2px solid ${isDarkMode ? '#1e293b' : '#e2e8f0'}; background: ${isDarkMode ? '#0f172a' : '#f8fafc'}; color: ${textColor}; font-size: ${baseSize}px; font-family: ${fontFamily}, -apple-system, sans-serif; cursor: pointer;"
                  >
                    <option value="light">💡 Luz</option>
                    <option value="thermostat">🌡️ Termostato</option>
                    <option value="lock">🔒 Fechadura</option>
                    <option value="camera">📹 Câmera</option>
                    <option value="speaker">🔊 Alto-falante</option>
                  </select>
                </div>
                
                <div>
                  <label for="deviceRoom" style="display: block; font-size: ${baseSize * 0.9}px; font-weight: 600; color: ${textColor}; margin-bottom: 8px;">Cômodo</label>
                  <input 
                    type="text" 
                    id="deviceRoom" 
                    required
                    placeholder="Ex: Sala de Estar"
                    style="width: 100%; padding: 14px 16px; border-radius: 12px; border: 2px solid ${isDarkMode ? '#1e293b' : '#e2e8f0'}; background: ${isDarkMode ? '#0f172a' : '#f8fafc'}; color: ${textColor}; font-size: ${baseSize}px; font-family: ${fontFamily}, -apple-system, sans-serif;"
                  />
                </div>
                
                <div style="display: flex; gap: 12px; margin-top: 8px;">
                  <button 
                    type="button"
                    id="cancelBtn"
                    style="flex: 1; padding: 14px; border-radius: 12px; background: ${secondaryColor}; color: white; font-weight: 700; font-size: ${baseSize}px; border: none; cursor: pointer; font-family: ${fontFamily}, -apple-system, sans-serif; transition: all 0.2s ease;"
                  >
                    Cancelar
                  </button>
                  <button 
                    type="submit"
                    id="submitDeviceBtn"
                    style="flex: 1; padding: 14px; border-radius: 12px; background: ${primaryColor}; color: white; font-weight: 700; font-size: ${baseSize}px; border: none; cursor: pointer; font-family: ${fontFamily}, -apple-system, sans-serif; box-shadow: 0 4px 12px ${primaryColor}40; transition: all 0.2s ease;"
                  >
                    Adicionar
                  </button>
                </div>
              </form>
            </div>
          </div>
        </div>
      `;

      renderDevicesList();

      document.getElementById('themeToggle').addEventListener('click', toggleTheme);
      document.getElementById('logoutBtn').addEventListener('click', handleLogout);
      document.getElementById('addDeviceBtn').addEventListener('click', openModal);
      document.getElementById('cancelBtn').addEventListener('click', closeModal);
      document.getElementById('deviceForm').addEventListener('submit', handleAddDevice);
    }

    function renderDevicesList() {
      const devicesList = document.getElementById('devicesList');
      const baseSize = config.font_size || defaultConfig.font_size;
      const fontFamily = config.font_family || defaultConfig.font_family;
      const surfaceColor = isDarkMode ? (config.surface_color || defaultConfig.surface_color) : '#ffffff';
      const textColor = isDarkMode ? (config.text_color || defaultConfig.text_color) : '#0f172a';
      const primaryColor = config.primary_action_color || defaultConfig.primary_action_color;

      if (devices.length === 0) {
        devicesList.innerHTML = `
          <div style="grid-column: 1 / -1; text-align: center; padding: 60px 20px; color: ${textColor}; opacity: 0.5;">
            <div style="font-size: 48px; margin-bottom: 16px;">🏠</div>
            <p style="font-size: ${baseSize * 1.1}px; font-weight: 600; margin-bottom: 8px;">Nenhum dispositivo ainda</p>
            <p style="font-size: ${baseSize * 0.9}px;">Clique em "Adicionar Dispositivo" para começar</p>
          </div>
        `;
        return;
      }

      devicesList.innerHTML = devices.map(device => {
        const icon = getDeviceIcon(device.device_type);
        return `
          <div class="device-card" style="background: ${isDarkMode ? '#0f172a' : '#f8fafc'}; border: 1px solid ${isDarkMode ? '#1e293b' : '#e2e8f0'}; box-shadow: 0 2px 8px rgba(0,0,0,0.04); border-radius: 18px; padding: 20px;">
            <div style="display: flex; justify-content: space-between; align-items: start; margin-bottom: 16px;">
              <div style="display: flex; align-items: center; gap: 12px; min-width: 0; flex: 1;">
                <div style="font-size: 36px; flex-shrink: 0;">${icon}</div>
                <div style="min-width: 0; flex: 1;">
                  <h3 style="font-size: ${baseSize * 1.05}px; font-weight: 700; color: ${textColor}; margin-bottom: 4px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">${device.device_name}</h3>
                  <p style="font-size: ${baseSize * 0.85}px; color: ${textColor}; opacity: 0.6; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">📍 ${device.room}</p>
                </div>
              </div>
              
              <button 
                class="toggle-switch"
                onclick="toggleDevice('${device.id}')"
                style="width: 52px; height: 28px; border-radius: 14px; background: ${device.status ? primaryColor : '#64748b'}; border: none; cursor: pointer; position: relative; transition: all 0.3s ease; box-shadow: inset 0 2px 4px rgba(0,0,0,0.1); flex-shrink: 0;"
              >
                <div style="width: 22px; height: 22px; border-radius: 50%; background: white; position: absolute; top: 3px; ${device.status ? 'right: 3px' : 'left: 3px'}; transition: all 0.3s ease; box-shadow: 0 2px 4px rgba(0,0,0,0.2);"></div>
              </button>
            </div>
            
            ${device.device_type === 'thermostat' ? `
              <div style="margin-top: 16px; padding: 16px; background: ${isDarkMode ? '#1e293b' : '#ffffff'}; border-radius: 14px; border: 1px solid ${isDarkMode ? '#334155' : '#e2e8f0'};">
                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px;">
                  <span style="font-size: ${baseSize * 0.9}px; color: ${textColor}; font-weight: 600;">Temperatura</span>
                  <span style="font-size: ${baseSize * 1.3}px; font-weight: 800; color: ${primaryColor};">${device.value || 22}°C</span>
                </div>
                <input 
                  type="range" 
                  min="16" 
                  max="30" 
                  value="${device.value || 22}"
                  onchange="updateDeviceValue('${device.id}', this.value)"
                  style="width: 100%; accent-color: ${primaryColor}; height: 8px; cursor: pointer;"
                />
              </div>
            ` : ''}
            
            <button 
              onclick="confirmDeleteDevice('${device.id}')"
              style="width: 100%; margin-top: 16px; padding: 10px; border-radius: 12px; background: transparent; color: #ef4444; font-size: ${baseSize * 0.88}px; border: 2px solid #ef4444; cursor: pointer; font-family: ${fontFamily}, -apple-system, sans-serif; font-weight: 600; transition: all 0.2s ease;"
              onmouseover="this.style.background='#ef4444'; this.style.color='white'"
              onmouseout="this.style.background='transparent'; this.style.color='#ef4444'"
            >
              🗑️ Remover
            </button>
          </div>
        `;
      }).join('');
    }

    function getDeviceIcon(type) {
      const icons = {
        light: '💡',
        thermostat: '🌡️',
        lock: '🔒',
        camera: '📹',
        speaker: '🔊'
      };
      return icons[type] || '📱';
    }

    async function toggleDevice(id) {
      const device = devices.find(d => d.id === id);
      if (!device) return;

      device.status = !device.status;
      
      const result = await window.dataSdk.update(device);
      if (result.isOk) {
        showToast(`${device.device_name} ${device.status ? 'ligado' : 'desligado'}`, "success");
      } else {
        showToast("Erro ao atualizar dispositivo", "error");
      }
    }

    async function updateDeviceValue(id, value) {
      const device = devices.find(d => d.id === id);
      if (!device) return;

      device.value = parseInt(value);
      
      const result = await window.dataSdk.update(device);
      if (result.isOk) {
        renderDevicesList();
      }
    }

    function confirmDeleteDevice(id) {
      const device = devices.find(d => d.id === id);
      if (!device) return;

      const card = event.target.closest('.device-card');
      const baseSize = config.font_size || defaultConfig.font_size;
      const fontFamily = config.font_family || defaultConfig.font_family;
      const textColor = isDarkMode ? (config.text_color || defaultConfig.text_color) : '#0f172a';
      const secondaryColor = config.secondary_action_color || defaultConfig.secondary_action_color;
      
      card.innerHTML = `
        <div style="text-align: center; padding: 32px 20px;">
          <div style="font-size: 48px; margin-bottom: 16px;">⚠️</div>
          <p style="font-size: ${baseSize * 1.1}px; font-weight: 600; margin-bottom: 8px; color: ${textColor};">Confirmar exclusão?</p>
          <p style="font-size: ${baseSize * 0.9}px; margin-bottom: 24px; color: ${textColor}; opacity: 0.7;">Esta ação não pode ser desfeita</p>
          <div style="display: flex; gap: 12px;">
            <button 
              onclick="cancelDelete('${id}')"
              style="flex: 1; padding: 12px; border-radius: 12px; background: ${secondaryColor}; color: white; border: none; cursor: pointer; font-family: ${fontFamily}, -apple-system, sans-serif; font-weight: 600;"
            >
              Cancelar
            </button>
            <button 
              onclick="deleteDevice('${id}')"
              style="flex: 1; padding: 12px; border-radius: 12px; background: #ef4444; color: white; border: none; cursor: pointer; font-family: ${fontFamily}, -apple-system, sans-serif; font-weight: 600;"
            >
              Confirmar
            </button>
          </div>
        </div>
      `;
    }

    function cancelDelete(id) {
      renderDevicesList();
    }

    async function deleteDevice(id) {
      const device = devices.find(d => d.id === id);
      if (!device) return;

      const result = await window.dataSdk.delete(device);
      if (result.isOk) {
        showToast("Dispositivo removido com sucesso", "success");
      } else {
        showToast("Erro ao remover dispositivo", "error");
      }
    }

    function openModal() {
      document.getElementById('modal').style.display = 'flex';
    }

    function closeModal() {
      document.getElementById('modal').style.display = 'none';
      document.getElementById('deviceForm').reset();
    }

    async function handleAddDevice(e) {
      e.preventDefault();

      if (devices.length >= 999) {
        showToast("Limite máximo de 999 dispositivos atingido", "error");
        return;
      }

      const submitBtn = document.getElementById('submitDeviceBtn');
      submitBtn.disabled = true;
      submitBtn.textContent = 'Adicionando...';
      submitBtn.style.opacity = '0.6';

      const newDevice = {
        id: Date.now().toString(),
        device_name: document.getElementById('deviceName').value,
        device_type: document.getElementById('deviceType').value,
        room: document.getElementById('deviceRoom').value,
        status: false,
        value: 22,
        created_at: new Date().toISOString()
      };

      const result = await window.dataSdk.create(newDevice);
      
      submitBtn.disabled = false;
      submitBtn.textContent = 'Adicionar';
      submitBtn.style.opacity = '1';

      if (result.isOk) {
        showToast("Dispositivo adicionado com sucesso!", "success");
        closeModal();
      } else {
        showToast("Erro ao adicionar dispositivo", "error");
      }
    }

    function toggleTheme() {
      isDarkMode = !isDarkMode;
      renderDashboard();
    }

    function handleLogout() {
      currentUser = null;
      showToast("Logout realizado com sucesso", "success");
      setTimeout(() => renderLogin(), 500);
    }

    function showToast(message, type) {
      const container = document.getElementById('toast-container');
      if (!container) return;

      const toast = document.createElement('div');
      const bgColor = type === 'success' ? '#10b981' : '#ef4444';
      
      toast.className = 'toast';
      toast.style.cssText = `
        background: ${bgColor};
        color: white;
        padding: 12px 20px;
        border-radius: 12px;
        margin-bottom: 10px;
        font-size: ${(config.font_size || defaultConfig.font_size) * 0.9}px;
        box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        font-family: ${config.font_family || defaultConfig.font_family}, -apple-system, sans-serif;
        font-weight: 600;
      `;
      toast.textContent = message;
      
      container.appendChild(toast);
      
      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(-100%)';
        setTimeout(() => toast.remove(), 300);
      }, 3000);
    }

    window.toggleDevice = toggleDevice;
    window.updateDeviceValue = updateDeviceValue;
    window.confirmDeleteDevice = confirmDeleteDevice;
    window.cancelDelete = cancelDelete;
    window.deleteDevice = deleteDevice;

    initApp();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9b8e349976a642a2',t:'MTc2NzU2NjA4OS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
