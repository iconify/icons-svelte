<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p58x7st3i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p58x7st3i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:budibase-logo-filled" {...props}></Icon>
