<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wb254gb1y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wb254gb1y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:vacuum-cleaner-filled" {...props}></Icon>
