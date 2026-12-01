<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b67nr7lzb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b67nr7lzb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:map-filled" {...props}></Icon>
