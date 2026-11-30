<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rlxixzbtj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rlxixzbtj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:rugby-ball" {...props}></Icon>
