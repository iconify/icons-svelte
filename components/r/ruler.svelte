<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sfasu5bsq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="sfasu5bsq"/><line x1="6.5" x2="6.5" y1="8" y2="10.5"/><line x1="10" x2="10" y1="8" y2="12"/><line x1="13.5" x2="13.5" y1="8" y2="10.5"/><line x1="17" x2="17" y1="8" y2="12"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ruler" {...props}></Icon>
