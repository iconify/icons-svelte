<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rs1ny-wus.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rs1ny-wus"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:message-language-filled" {...props}></Icon>
