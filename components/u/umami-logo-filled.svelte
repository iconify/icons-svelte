<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bnw9sybzw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bnw9sybzw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:umami-logo-filled" {...props}></Icon>
