<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i7z1-jbay.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i7z1-jbay"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ansible-logo-filled" {...props}></Icon>
