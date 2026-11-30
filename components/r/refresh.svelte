<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kbr7ogbxn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kbr7ogbxn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:refresh" {...props}></Icon>
