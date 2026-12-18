<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a6p68lpoe.css';
import '../../css/v/vkkqk5bct.css';
import '../../css/u/u68nk_wpb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a6p68lpoe"/><path class="vkkqk5bct"/><circle class="u68nk_wpb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:squirrel" {...props}></Icon>
