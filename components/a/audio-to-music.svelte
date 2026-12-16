<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nqf6xabka.css';
import '../../css/v/vuenz7vex.css';
import '../../css/m/mgcpn2m7j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nqf6xabka"/><path class="vuenz7vex"/><path class="mgcpn2m7j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:audio-to-music" {...props}></Icon>
