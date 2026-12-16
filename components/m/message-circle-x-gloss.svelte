<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nphrf1bol.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nphrf1bol"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:message-circle-x-gloss" {...props}></Icon>
