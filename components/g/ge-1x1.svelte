<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/erzf03bmv.css';
import '../../css/t/t7gwqghcs.css';
import '../../css/h/hqiwlxmed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="erzf03bmv"/><path class="t7gwqghcs"/><path class="hqiwlxmed"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ge-1x1" {...props}></Icon>
