<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/si4k9bcrr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="10" y1="4" y2="10"/><line x1="20" x2="14" y1="4" y2="10"/><line x1="20" x2="14" y1="20" y2="14"/><line x1="4" x2="10" y1="20" y2="14"/><path class="si4k9bcrr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrows-minimize" {...props}></Icon>
