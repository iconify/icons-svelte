<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/etw0wlxqy.css';
import '../../css/h/h0eizju8b.css';
import '../../css/j/jzv3k28yc.css';
import '../../css/y/yirxaabex.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="etw0wlxqy"/><path class="h0eizju8b"/><path class="jzv3k28yc"/><path class="yirxaabex"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:move-left-duotone" {...props}></Icon>
