<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z-bf3xbdx.css';
import '../../css/g/gga6m68da.css';
import '../../css/r/r4eg_743o.css';
import '../../css/z/zd4qyt5ck.css';
import '../../css/v/vbcw7lbed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="z-bf3xbdx"/><path class="gga6m68da"/><path class="r4eg_743o"/><path class="zd4qyt5ck"/><path class="vbcw7lbed"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:es-pv-4x3" {...props}></Icon>
