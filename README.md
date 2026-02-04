# bundeli-ar-dish
AR dish for restraunt
<!DOCTYPE html>
<html>
<head>
<script src="https://aframe.io/releases/1.2.0/aframe.min.js"></script>
<script src="https://raw.githack.com/AR-js-org/AR.js/master/aframe/build/aframe-ar.js"></script>
</head>
<body style="margin:0">
<a-scene embedded arjs>
<a-marker preset="hiro">
<a-entity gltf-model="dish.glb" scale="0.5 0.5 0.5"></a-entity>
</a-marker>
<a-entity camera></a-entity>
</a-scene>
</body>
</html>
