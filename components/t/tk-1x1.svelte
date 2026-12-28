<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eu_afbskh.css';
import '../../css/x/xcpu1hbys.css';
import '../../css/c/cx6hn8bpj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="eu_afbskh"/><path class="xcpu1hbys"/><path class="cx6hn8bpj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:tk-1x1" {...props}></Icon>
