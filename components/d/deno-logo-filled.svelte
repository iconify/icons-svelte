<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t4c3bopma.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t4c3bopma"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:deno-logo-filled" {...props}></Icon>
