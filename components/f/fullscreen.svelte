<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w20ilc_uh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w20ilc_uh"/><line x1="9.5" x2="6.5" y1="9.5" y2="6.5"/><line x1="14.5" x2="17.5" y1="9.5" y2="6.5"/><line x1="14.5" x2="17.5" y1="14.5" y2="17.5"/><line x1="9.5" x2="6.5" y1="14.5" y2="17.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fullscreen" {...props}></Icon>
