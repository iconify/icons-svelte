<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gqo9sr7fl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gqo9sr7fl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:camera-selfie-filled" {...props}></Icon>
