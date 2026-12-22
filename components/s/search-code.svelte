<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/w/wowe9jk4g.css';
import '../../css/u/u9box-_2l.css';
import '../../css/g/gy7nq373c.css';
import '../../css/p/pszbcab6s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="wowe9jk4g"/><path class="u9box-_2l"/><path class="gy7nq373c"/><path class="pszbcab6s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:search-code" {...props}></Icon>
