<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/inupa1b1v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="inupa1b1v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nextra-logo-filled" {...props}></Icon>
