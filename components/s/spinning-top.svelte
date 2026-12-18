<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w_ydivxhx.css';
import '../../css/n/ndyd_sqle.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w_ydivxhx"/><line x1="12" x2="12" y1="2.75" y2="6.75"/><path class="ndyd_sqle"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:spinning-top" {...props}></Icon>
