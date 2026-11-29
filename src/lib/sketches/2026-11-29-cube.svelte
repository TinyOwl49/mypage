<script lang="ts">
	import { T, useTask } from "@threlte/core";
	import { OrbitControls } from "@threlte/extras";

	let rotation = $state(0);
	useTask((delta) => {
		rotation += delta * 0.6;
	});
</script>

<T.PerspectiveCamera makeDefault position={[3, 2.5, 4]}>
	<OrbitControls enableDamping enableZoom={false} />
</T.PerspectiveCamera>

<T.AmbientLight intensity={0.4} />
<T.DirectionalLight position={[4, 6, -3]} intensity={4} />

<T.Mesh rotation.y={rotation} rotation.x={rotation * 0.5}>
	<T.BoxGeometry args={[1.5, 1.5, 1.5]} />
	<T.MeshStandardMaterial color="#779aa2" roughness={0.4} />
</T.Mesh>

<T.Mesh position.y={-1.6} rotation.x={-Math.PI / 2}>
	<T.CircleGeometry args={[3, 48]} />
	<T.MeshStandardMaterial color="#1e3550" />
</T.Mesh>
