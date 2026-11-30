<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/r6r2xpbcu.css';
import '../../css/z/zmuljubko.css';
import '../../css/j/j2mr_t40m.css';
import '../../css/o/ogac021hk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="r6r2xpbcu"/><path class="zmuljubko"/><path class="j2mr_t40m"/><path class="ogac021hk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sticky-note-minus-duotone" {...props}></Icon>
