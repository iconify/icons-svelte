<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yihqy5nep.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yihqy5nep"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:google-cloud-logo-filled" {...props}></Icon>
