<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uy6cncu5z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uy6cncu5z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-navigation" {...props}></Icon>
