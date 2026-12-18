<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/x-0h52l8w.css';
import '../../css/b/bs3-vevzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x-0h52l8w"/><line x1="16.5" x2="7.5" y1="3.75" y2="20.25"/><path class="bs3-vevzd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fraction" {...props}></Icon>
