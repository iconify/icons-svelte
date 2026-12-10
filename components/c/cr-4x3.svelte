<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nv9qcacyl.css';
import '../../css/l/lppcq15os.css';
import '../../css/p/pxs4cphfa.css';
import '../../css/s/s5co7sbnl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<g class="nv9qcacyl"><path class="lppcq15os"/><path class="pxs4cphfa"/><path class="s5co7sbnl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:cr-4x3" {...props}></Icon>
