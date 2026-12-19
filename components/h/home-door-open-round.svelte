<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rzc4aehvg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rzc4aehvg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-door-open-round" {...props}></Icon>
