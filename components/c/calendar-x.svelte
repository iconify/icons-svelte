<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkv48acbf.css';
import '../../css/p/p9ypwgl8j.css';
import '../../css/t/tfdt03hvu.css';
import '../../css/n/nbtnjvy8y.css';
import '../../css/t/tb2gjsz1v.css';
import '../../css/z/zw6ateyqv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="p9ypwgl8j"/><path class="tfdt03hvu wm-shine"/><path class="nbtnjvy8y wm-k"/><path class="tb2gjsz1v wm-a"/><path class="wm-deco zw6ateyqv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-kawaii:calendar-x" {...props}></Icon>
