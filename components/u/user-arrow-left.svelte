<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p1c0-d4nu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p1c0-d4nu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-arrow-left" {...props}></Icon>
