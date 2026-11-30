<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bh4i9zb7a.css';
import '../../css/t/t_9he3b8t.css';
import '../../css/u/u8sr0jbwl.css';
import '../../css/s/s13ysjbyf.css';
import '../../css/j/jnotjrbwj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="bh4i9zb7a"/><path class="t_9he3b8t"/><path class="u8sr0jbwl"/><path class="s13ysjbyf"/><path class="jnotjrbwj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:summary" {...props}></Icon>
