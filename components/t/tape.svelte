<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sbkpu8b6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sbkpu8b6b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tape" {...props}></Icon>
