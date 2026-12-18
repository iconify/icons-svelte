<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rqcdhwbgp.css';
import '../../css/h/hpao11bbr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rqcdhwbgp"/><line x1="3" x2="8.5" y1="12.75" y2="12.75"/><path class="hpao11bbr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:api-settings" {...props}></Icon>
