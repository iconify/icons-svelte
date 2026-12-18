<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jqju40boj.css';
import '../../css/n/nzym2pdoq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jqju40boj"/><line x1="3" x2="21" y1="10.5" y2="10.5"/><path class="nzym2pdoq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cash-box" {...props}></Icon>
