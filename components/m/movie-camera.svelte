<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k4h0en3ea.css';
import '../../css/q/q0h88ubjs.css';
import '../../css/l/l-_od8b0l.css';
import '../../css/l/l04l4iqam.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="k4h0en3ea"/><path class="q0h88ubjs"/><circle class="l-_od8b0l"/><circle class="l04l4iqam"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:movie-camera" {...props}></Icon>
