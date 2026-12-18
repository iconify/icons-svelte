<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pplk_2bzn.css';
import '../../css/x/xzkp5oi-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pplk_2bzn"/><path class="xzkp5oi-l"/><line x1="8" x2="11" y1="18.75" y2="18.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:oil-spill" {...props}></Icon>
