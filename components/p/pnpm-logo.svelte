<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cwusa2rfn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cwusa2rfn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pnpm-logo" {...props}></Icon>
