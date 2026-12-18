<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/za66341lp.css';
import '../../css/o/ons53cb4g.css';
import '../../css/f/f2217fbwh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="za66341lp"/><line x1="12" x2="12" y1="4.5" y2="19.5"/><circle class="ons53cb4g"/><path class="f2217fbwh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:soccer-field" {...props}></Icon>
