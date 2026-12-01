<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nu-vq3-sp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nu-vq3-sp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:server-2-filled" {...props}></Icon>
