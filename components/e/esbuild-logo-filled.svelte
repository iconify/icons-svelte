<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/emi1dmyjt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="emi1dmyjt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:esbuild-logo-filled" {...props}></Icon>
