<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/x7u4zea6h.css';
import '../../css/h/hlu85ipeu.css';
import '../../css/g/gskxdgb5q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="x7u4zea6h"/><path class="hlu85ipeu"/><path class="gskxdgb5q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:timer-2-outline" {...props}></Icon>
