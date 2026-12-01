<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j81pkex_z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j81pkex_z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:vocabulary-filled" {...props}></Icon>
