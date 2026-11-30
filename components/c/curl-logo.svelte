<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vu2nqnbrc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vu2nqnbrc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:curl-logo" {...props}></Icon>
