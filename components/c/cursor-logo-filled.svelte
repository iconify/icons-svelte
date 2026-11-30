<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kv4-e1b2i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kv4-e1b2i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cursor-logo-filled" {...props}></Icon>
