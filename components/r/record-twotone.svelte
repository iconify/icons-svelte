<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qm5ye8tqq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qm5ye8tqq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:record-twotone" {...props}></Icon>
