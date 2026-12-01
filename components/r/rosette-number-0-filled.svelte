<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mu3fiw4im.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mu3fiw4im"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:rosette-number-0-filled" {...props}></Icon>
