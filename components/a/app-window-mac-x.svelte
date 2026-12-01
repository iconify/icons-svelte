<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t-ngo01af.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t-ngo01af"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:app-window-mac-x" {...props}></Icon>
