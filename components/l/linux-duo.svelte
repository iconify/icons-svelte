<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jy24-cc2f.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/advz55bqi.css';
import '../../css/n/n22oisb3y.css';
import '../../css/a/aw531p6wm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jy24-cc2f secondary"/><g class="dt0cm9dhy primary"><path class="advz55bqi"/><path class="n22oisb3y"/><path class="aw531p6wm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:linux-duo" {...props}></Icon>
