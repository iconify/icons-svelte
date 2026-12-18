<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rfelw5qjr.css';
import '../../css/q/qmyhzlbfb.css';
import '../../css/f/f87wa0bbs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rfelw5qjr"/><rect class="qmyhzlbfb"/><path class="f87wa0bbs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dual-sim" {...props}></Icon>
