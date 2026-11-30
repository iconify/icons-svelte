<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/z0ng_kbsa.css';
import '../../css/g/gf9pi7bzp.css';
import '../../css/x/x61v8tbig.css';
import '../../css/c/c-98r755i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="z0ng_kbsa"/><path class="gf9pi7bzp"/><path class="z0ng_kbsa"/><path class="x61v8tbig"/><path class="c-98r755i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:broom-duotone" {...props}></Icon>
