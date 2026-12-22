<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/a/a6_kgxb0s.css';
import '../../css/p/pf0sh9bzy.css';
import '../../css/e/e7hfl5tql.css';
import '../../css/z/zilvr2bbp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="a6_kgxb0s"/><path class="pf0sh9bzy"/><path class="e7hfl5tql"/><path class="zilvr2bbp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:chart-bar-increasing" {...props}></Icon>
