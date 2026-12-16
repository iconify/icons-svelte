<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kp4c206zv.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f1ojpstto.css';
import '../../css/l/l33lwybrc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kp4c206zv secondary"/><g class="dt0cm9dhy primary"><path class="f1ojpstto"/><path class="l33lwybrc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:arch-linux-duo" {...props}></Icon>
