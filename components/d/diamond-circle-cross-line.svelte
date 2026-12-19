<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fda9xomry.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fda9xomry"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-circle-cross-line" {...props}></Icon>
