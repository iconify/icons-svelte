<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rv8_5g1qm.css';
import '../../css/s/s0n2a-kad.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="rv8_5g1qm"/><path class="s0n2a-kad"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:eu-4x3" {...props}></Icon>
