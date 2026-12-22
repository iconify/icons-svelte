<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/v/vb6u1lbym.css';
import '../../css/w/wcx5igbpn.css';
import '../../css/s/s2m4occtn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="vb6u1lbym"/><path class="wcx5igbpn"/><path class="s2m4occtn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:camera-off" {...props}></Icon>
