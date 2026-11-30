<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/azj37obeu.css';
import '../../css/b/bq399ntue.css';
import '../../css/l/l_xf1jbjc.css';
import '../../css/y/yc1n9ns-t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="azj37obeu"/><path class="bq399ntue"/><path class="l_xf1jbjc"/><path class="yc1n9ns-t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:non-binary" {...props}></Icon>
