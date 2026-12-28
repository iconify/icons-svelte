<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r4ucbmb_z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r4ucbmb_z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:keyboard-keypad-enter" {...props}></Icon>
