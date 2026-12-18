<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wjdxlc6cl.css';
import '../../css/s/srrnr5zyi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="wjdxlc6cl"/><circle class="srrnr5zyi"/><line x1="11.5" x2="18" y1="10.25" y2="10.25"/><line x1="11.5" x2="15.5" y1="13.75" y2="13.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:toast" {...props}></Icon>
