<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k337cmhlp.css';
import '../../css/r/rh3-qmjro.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="k337cmhlp"/><path class="rh3-qmjro"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:dk-1x1" {...props}></Icon>
