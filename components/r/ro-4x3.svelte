<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nv9qcacyl.css';
import '../../css/l/lf4r4vber.css';
import '../../css/q/qxelt57dk.css';
import '../../css/b/b1-ybdbrq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<g class="nv9qcacyl"><path class="lf4r4vber"/><path class="qxelt57dk"/><path class="b1-ybdbrq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ro-4x3" {...props}></Icon>
