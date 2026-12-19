<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lgz0z6bcd.css';
import '../../css/n/ndauup_rh.css';
import '../../css/a/agenj5bbj.css';
import '../../css/g/gv97-u6oj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lgz0z6bcd"/><path class="ndauup_rh"/><path class="agenj5bbj"/><path class="gv97-u6oj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:smart-home-bulk" {...props}></Icon>
