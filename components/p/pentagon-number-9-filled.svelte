<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vft395-3a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vft395-3a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:pentagon-number-9-filled" {...props}></Icon>
