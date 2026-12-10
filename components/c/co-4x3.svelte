<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nv9qcacyl.css';
import '../../css/t/tz3q-tbom.css';
import '../../css/f/fi_400cvl.css';
import '../../css/v/vu4_td0kh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<g class="nv9qcacyl"><path class="tz3q-tbom"/><path class="fi_400cvl"/><path class="vu4_td0kh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:co-4x3" {...props}></Icon>
