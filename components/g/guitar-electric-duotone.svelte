<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b8q0hxbzt.css';
import '../../css/z/zxklj6bww.css';
import '../../css/e/ef8hlib2d.css';
import '../../css/e/e2l4p1bil.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="b8q0hxbzt"/><path class="zxklj6bww"/><path class="ef8hlib2d"/><path class="b8q0hxbzt"/><path class="e2l4p1bil"/><path class="zxklj6bww"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:guitar-electric-duotone" {...props}></Icon>
