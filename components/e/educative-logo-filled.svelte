<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r0b77_bdg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r0b77_bdg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:educative-logo-filled" {...props}></Icon>
