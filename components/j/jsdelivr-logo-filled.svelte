<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/elz4_e-rf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="elz4_e-rf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:jsdelivr-logo-filled" {...props}></Icon>
