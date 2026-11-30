<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jjxhe3bwd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jjxhe3bwd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:deno-deploy-logo-filled" {...props}></Icon>
