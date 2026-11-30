<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f0n0spbiv.css';
import '../../css/s/syt-cogrr.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/o/ohnxhybhx.css';
import '../../css/a/aprjbblaz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f0n0spbiv"/><path class="syt-cogrr"/><path class="boz1ay-3b"/><path class="ohnxhybhx"/><path class="aprjbblaz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:file-plus-corner-duotone" {...props}></Icon>
