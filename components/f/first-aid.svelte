<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sbc-kabjp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sbc-kabjp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:first-aid" {...props}></Icon>
