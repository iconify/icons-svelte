<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oq9-scb0z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oq9-scb0z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:frustum-filled" {...props}></Icon>
