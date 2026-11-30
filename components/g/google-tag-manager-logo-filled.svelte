<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bjcs9kucq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bjcs9kucq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:google-tag-manager-logo-filled" {...props}></Icon>
