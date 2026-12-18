<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yd5prybti.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="19" y1="4.5" y2="4.5"/><line x1="3" x2="19" y1="9.5" y2="9.5"/><line x1="3" x2="10.5" y1="14.5" y2="14.5"/><path class="yd5prybti"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:playlist-lock" {...props}></Icon>
