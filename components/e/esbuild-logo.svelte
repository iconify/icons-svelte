<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m-bv9rpyw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m-bv9rpyw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:esbuild-logo" {...props}></Icon>
