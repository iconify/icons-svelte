<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iihnxubhb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":186,"height":174};
const content = `<path class="iihnxubhb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:retain-dark" {...props}></Icon>
