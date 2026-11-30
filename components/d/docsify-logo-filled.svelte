<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bje0n9baq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bje0n9baq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:docsify-logo-filled" {...props}></Icon>
