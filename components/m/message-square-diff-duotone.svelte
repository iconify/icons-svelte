<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zistk-b0s.css';
import '../../css/f/fkf_gcbra.css';
import '../../css/f/f2vh026ub.css';
import '../../css/h/hgjyjobhk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zistk-b0s"/><path class="zistk-b0s"/><path class="fkf_gcbra"/><path class="f2vh026ub"/><path class="hgjyjobhk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-square-diff-duotone" {...props}></Icon>
