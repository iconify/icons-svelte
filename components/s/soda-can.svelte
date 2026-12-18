<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hpp0g_bjf.css';
import '../../css/q/qbycclbzz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hpp0g_bjf"/><line x1="6.5" x2="17.5" y1="7" y2="7"/><path class="qbycclbzz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:soda-can" {...props}></Icon>
