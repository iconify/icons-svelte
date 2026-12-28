<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2kvgvbvc.css';
import '../../css/x/xp2khwvbv.css';
import '../../css/y/yffit0brs.css';
import '../../css/c/cjzavvbav.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<g class="d2kvgvbvc"><path class="xp2khwvbv"/><path class="yffit0brs"/><path class="cjzavvbav"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ci-4x3" {...props}></Icon>
