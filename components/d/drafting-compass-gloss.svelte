<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ezn_jbc-b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ezn_jbc-b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:drafting-compass-gloss" {...props}></Icon>
