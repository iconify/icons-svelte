<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pzn6nsb5z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pzn6nsb5z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:perspective-filled" {...props}></Icon>
