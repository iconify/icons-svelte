<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p9mrrwbkc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p9mrrwbkc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:clapperboard-play" {...props}></Icon>
