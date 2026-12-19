<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/c/cfiluxden.css';
import '../../css/i/ia8yb7adm.css';
import '../../css/o/o8mkbg58d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="cfiluxden"/><path class="ia8yb7adm"/><path class="o8mkbg58d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:status-twotone" {...props}></Icon>
