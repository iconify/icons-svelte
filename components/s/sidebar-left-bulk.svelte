<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/xqi2kobzr.css';
import '../../css/h/hdoi367pt.css';
import '../../css/i/id_7cyl2u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xqi2kobzr"/><path class="hdoi367pt"/><path class="id_7cyl2u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sidebar-left-bulk" {...props}></Icon>
