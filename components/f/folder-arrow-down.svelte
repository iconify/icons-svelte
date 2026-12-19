<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s8z4j_8oh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s8z4j_8oh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-arrow-down" {...props}></Icon>
