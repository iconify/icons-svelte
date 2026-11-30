<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i2r06kbfu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i2r06kbfu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eclipse-adoptium-logo-filled" {...props}></Icon>
