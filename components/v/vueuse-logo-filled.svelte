<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n557labqt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n557labqt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vueuse-logo-filled" {...props}></Icon>
