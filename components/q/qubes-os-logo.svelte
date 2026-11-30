<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/af38czbqc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="af38czbqc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:qubes-os-logo" {...props}></Icon>
