<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/n2xha9bsb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n2xha9bsb"/><line x1="8.5" x2="15.5" y1="3.5" y2="3.5"/><line x1="12" x2="12" y1="3.5" y2="6.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:propeller-plane" {...props}></Icon>
