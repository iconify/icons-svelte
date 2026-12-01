<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h-av0lbsl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h-av0lbsl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:typeface-filled" {...props}></Icon>
