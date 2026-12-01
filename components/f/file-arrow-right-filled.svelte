<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ie-tx7sym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ie-tx7sym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:file-arrow-right-filled" {...props}></Icon>
