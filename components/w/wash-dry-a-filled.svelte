<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wb3e17b8u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wb3e17b8u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:wash-dry-a-filled" {...props}></Icon>
