<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p88g08c1u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p88g08c1u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shieldsio-logo-filled" {...props}></Icon>
