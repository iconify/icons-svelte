<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rk4bzgbtu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rk4bzgbtu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:file-signature-gloss" {...props}></Icon>
