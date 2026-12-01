<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n88u7iw6r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n88u7iw6r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:hexagonal-pyramid-filled" {...props}></Icon>
