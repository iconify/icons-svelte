<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/a4mvd_x-x.css';
import '../../css/o/o9o482bgl.css';
import '../../css/c/cfd43lbgp.css';
import '../../css/r/r182r524c.css';
import '../../css/y/ydrs0ob2l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="a4mvd_x-x"/><path class="o9o482bgl"/><path class="cfd43lbgp"/><path class="r182r524c"/><path class="ydrs0ob2l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:waves-ladder" {...props}></Icon>
