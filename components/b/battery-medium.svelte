<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mtg3-abgq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mtg3-abgq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-medium" {...props}></Icon>
