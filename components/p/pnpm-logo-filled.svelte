<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cp8_s9bsh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cp8_s9bsh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pnpm-logo-filled" {...props}></Icon>
