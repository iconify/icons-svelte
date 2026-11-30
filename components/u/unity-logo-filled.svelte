<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t1j523oix.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t1j523oix"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:unity-logo-filled" {...props}></Icon>
