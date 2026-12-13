<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pdvc7db2n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pdvc7db2n primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:behance-duotone" {...props}></Icon>
