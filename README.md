# Gestur-Ink

An advanced web-based air drawing application that uses hand gesture recognition to create digital art through webcam interaction. Draw in the air with your finger, control tools with hand gestures, and create beautiful artwork without ever touching the screen.

## ✨ Features

### Advanced Gesture Controls
- **🖐️ Open Palm Activation**: Hold an open palm for 1 second to enable drawing mode
- **👆 Finger Drawing**: Point with your index finger to draw smooth lines
- **✊ Fist Undo**: Make a closed fist and hold for 1 second to undo your last stroke
- **⏰ Smart Auto-Disable**: Drawing mode automatically turns off after 2 seconds of inactivity

### Professional Drawing Tools
- **🎨 Full Color Picker**: Choose any color with the built-in color picker
- **📏 Adjustable Brush Size**: Scale from 2 to 50 pixels for fine details or bold strokes
- **🖌️ Multiple Brush Types**:
  - **Round Brush**: Classic circular brush for general drawing
  - **Natural Flat**: Flat brush for broader strokes
  - **Shader (Soft)**: Semi-transparent brush for shading effects
  - **Stencil (Textured)**: Dotted pattern for artistic textures
  - **Liner (Fine)**: Ultra-fine brush for detailed work
- **🧽 Smart Eraser**: Gesture-controlled eraser with size adjustment
- **🗑️ Clear Canvas**: Instantly clear all artwork to start fresh

### Intelligent Features
- **📚 Drawing History**: Complete stroke history with multi-level undo
- **🔄 Auto-Mode Management**: Seamless transitions between drawing and idle states
- **⏱️ Gesture Timing**: Precise timing requirements prevent accidental actions
- **🎯 Movement Tracking**: Intelligent finger movement detection with inactivity timeout

### Visual Experience
- **🌈 Animated Rainbow Title**: Colorful bouncing letter animation
- **👁️ Background Toggle**: Switch between webcam view and clean white background
- **💾 Smart Save Options**: Save with current background (webcam or white)
- **📱 Responsive Design**: Optimized interface for both desktop and mobile devices

### User Interface
- **🎛️ Side Tool Panel**: Organized controls with hover tooltips
- **📊 Real-time Status**: Live feedback on current actions and modes
- **❓ Comprehensive Help**: Built-in help modal with detailed instructions
- **🎨 Modern Design**: Clean, gradient-based interface with smooth animations

## 🚀 Getting Started

### Requirements
- Modern web browser (Chrome, Firefox, Edge recommended)
- Webcam access
- Well-lit environment for optimal hand detection
- Stable internet connection for loading MediaPipe libraries

### Quick Start
1. Open `gestur-ink/index.html` in your web browser
2. Allow camera permissions when prompted
3. Wait for "Loading..." to change to status message
4. Show an open palm to the camera and hold for 1 second
5. Start drawing by pointing with your index finger!

## 🎯 How to Use

### Getting Started with Drawing
1. **Enable Drawing Mode**
   - Show an open palm with fingers spread wide
   - Hold the gesture steady for 1 second
   - Status will confirm "Drawing enabled!"

2. **Start Creating**
   - Point with your index finger (keep other fingers relaxed)
   - Move your finger to draw lines on the canvas
   - Your movements are tracked in real-time

3. **Automatic Features**
   - Drawing mode automatically disables after 2 seconds of no movement
   - Show open palm again to re-enable when needed

### Advanced Controls

#### Undo Function
- Make a tight closed fist with all fingers
- Hold for 1 second to undo the last stroke
- Wait for the 1-second cooldown before drawing again

#### Tool Customization
- **Color**: Click the color picker to choose any color
- **Size**: Use the slider to adjust brush thickness (2-50 pixels)
- **Type**: Select from 5 different brush types in the dropdown
- **Eraser**: Click the eraser button and use normal drawing gestures

#### Background Options
- **Toggle View**: Switch between webcam background and white background
- **Save**: Automatically saves with the currently selected background

## 🎨 Brush Types Explained

| Brush Type | Description | Best For |
|------------|-------------|----------|
| **Round Brush** | Standard circular brush | General drawing, outlines |
| **Natural Flat** | Flat brush with squared edges | Bold strokes, filling areas |
| **Shader (Soft)** | Semi-transparent with soft edges | Shading, blending effects |
| **Stencil (Textured)** | Dotted/dashed pattern | Artistic textures, patterns |
| **Liner (Fine)** | Ultra-fine 2px brush | Detailed work, fine lines |

## 🤚 Hand Gesture Guide

### Required Gestures

#### ✋ Open Palm (Enable Drawing)
- **Purpose**: Activate drawing mode
- **How**: Spread all fingers wide, thumb extended
- **Duration**: Hold for 1 second
- **Tip**: Ensure all fingertips are visible and separated

#### 👆 Drawing Gesture
- **Purpose**: Create artwork
- **How**: Point with index finger, keep other fingers relaxed
- **Duration**: Continuous movement
- **Tip**: Make steady, deliberate movements for smooth lines

#### ✊ Closed Fist (Undo)
- **Purpose**: Remove last stroke
- **How**: Close all fingers into a tight fist
- **Duration**: Hold for 1 second
- **Tip**: Ensure thumb is tucked close to other fingers

### Automatic Behaviors
- **Inactivity Timeout**: 2 seconds without movement disables drawing
- **Cooldown Period**: 1 second wait after undo before drawing resumes
- **Hand Loss Reset**: Drawing mode resets when no hand is detected

## 💡 Tips for Best Results

### Optimal Setup
- **Lighting**: Use bright, even lighting to avoid shadows
- **Background**: Position yourself against a contrasting background
- **Camera Position**: Ensure your hand fits comfortably in the camera frame
- **Distance**: Maintain consistent distance from the camera

### Drawing Techniques
- **Steady Movements**: Slower, deliberate movements create smoother lines
- **Gesture Precision**: Hold gestures for the full required duration
- **Practice**: Try different brush types to find your preferred style
- **Composition**: Use background toggle to see your artwork clearly

### Troubleshooting
- **Gestures Not Working**: Improve lighting and hand visibility
- **Jumpy Lines**: Move more slowly and steadily
- **Accidental Marks**: Wait for auto-disable between drawing sessions
- **Undo Not Working**: Ensure fist is held for full 1 second

## 🛠️ Technical Details

### Core Technologies
- **MediaPipe Hands**: Real-time hand landmark detection
- **TensorFlow.js**: Machine learning inference engine
- **HTML5 Canvas**: High-performance 2D graphics rendering
- **Vanilla JavaScript**: Application logic and gesture processing

### Browser Compatibility
- **Chrome**: Full support ✅ (Recommended)
- **Firefox**: Full support ✅
- **Edge**: Full support ✅
- **Safari**: Limited MediaPipe support ⚠️

### Performance
- **Real-time Processing**: 30+ FPS hand tracking
- **Low Latency**: Immediate gesture response
- **Memory Efficient**: Optimized drawing history management
- **Responsive**: Smooth animations and transitions

## 📱 Mobile Support

Gestur-Ink includes full mobile optimization:

### Mobile Features
- **Responsive Layout**: Tool panel adapts to horizontal layout
- **Touch-Friendly**: Larger touch targets for mobile interaction
- **Mobile Camera**: Optimized for front-facing mobile cameras
- **Adaptive UI**: Interface elements scale appropriately

### Mobile Usage Tips
- Use landscape orientation for better drawing space
- Ensure good lighting for mobile camera hand detection
- Tool panel automatically reorganizes for touch interaction

## 🎨 Advanced Features

### Drawing History System
- Complete stroke-by-stroke history tracking
- Intelligent undo system that removes entire strokes
- Memory-efficient storage of drawing data
- Real-time stroke counting and management

### Smart Status System
- Real-time feedback on all user actions
- Gesture detection progress indicators
- Tool state confirmations
- Error and guidance messages

### Help Integration
- Comprehensive in-app help system
- Animated title elements with consistent branding
- Detailed gesture instructions with visual descriptions
- Tips and troubleshooting guidance

## 🔮 Usage Scenarios

### Creative Applications
- **Digital Art**: Create original artwork with natural hand movements
- **Presentations**: Draw diagrams and illustrations during video calls
- **Education**: Interactive teaching with gesture-based drawing
- **Accessibility**: Touch-free drawing for users with mobility limitations

### Professional Use
- **Design Mockups**: Quick sketching and ideation
- **Annotation**: Mark up images and documents
- **Demonstration**: Show concepts through air drawing
- **Collaboration**: Share creative sessions via screen sharing

## 🚧 Known Limitations

- Requires good lighting conditions for optimal performance
- Single-hand operation only (currently)
- Browser-dependent MediaPipe support
- Requires stable internet for initial library loading

## 🔄 Future Enhancements

- Multi-hand gesture support
- Additional brush effects and textures
- Shape recognition and auto-completion
- Session recording and playback
- Collaborative real-time drawing
- Advanced gesture shortcuts
- Cloud save functionality

---

**Ready to start creating?** Open `gestur-ink/index.html` in your browser and let your imagination flow through the air! ✨