<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cw36_6mco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cw36_6mco"/><line x1="7.5" x2="7.5" y1="16.5" y2="11"/><line x1="11.5" x2="11.5" y1="11" y2="7"/><line x1="15.5" x2="15.5" y1="7" y2="10.5"/><line x1="19.5" x2="19.5" y1="16.5" y2="10.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chart-waterfall" {...props}></Icon>
