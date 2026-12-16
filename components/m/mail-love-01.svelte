<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/q/qoiw5mb4k.css';
import '../../css/c/cg2b5cc6t.css';
import '../../css/o/oc48atbgu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="qoiw5mb4k"/><path class="cg2b5cc6t"/><path class="oc48atbgu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:mail-love-01" {...props}></Icon>
