<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yabgdgbxo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yabgdgbxo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:creative-commons-logo" {...props}></Icon>
