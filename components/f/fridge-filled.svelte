<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i-sc3gecf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i-sc3gecf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:fridge-filled" {...props}></Icon>
