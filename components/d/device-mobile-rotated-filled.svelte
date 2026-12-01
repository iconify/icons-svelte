<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n8c0zcb3a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n8c0zcb3a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:device-mobile-rotated-filled" {...props}></Icon>
