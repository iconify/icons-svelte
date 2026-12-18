<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr9vd4-ii.css';
import '../../css/b/b-kkkubei.css';
import '../../css/z/z7v6inbxt.css';
import '../../css/n/n-2g1to4h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="b-kkkubei"/><path class="z7v6inbxt"/></g><path class="n-2g1to4h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-horizontal-contrast" {...props}></Icon>
