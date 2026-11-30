<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kqs2ksbmp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kqs2ksbmp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ts-node-logo" {...props}></Icon>
