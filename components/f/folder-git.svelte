<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/n/n0c-4pb_d.css';
import '../../css/c/cfbdwcj6g.css';
import '../../css/g/g0o_vr2vx.css';
import '../../css/u/u6r095btk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="n0c-4pb_d"/><path class="cfbdwcj6g"/><path class="g0o_vr2vx"/><path class="u6r095btk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:folder-git" {...props}></Icon>
