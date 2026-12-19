<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tl18vzb7a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tl18vzb7a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-branch-up" {...props}></Icon>
