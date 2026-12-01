<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iw4el70hf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iw4el70hf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:traffic-lights-filled" {...props}></Icon>
