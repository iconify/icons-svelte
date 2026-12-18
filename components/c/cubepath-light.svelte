<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lfdvwbcun.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="lfdvwbcun"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:cubepath-light" {...props}></Icon>
