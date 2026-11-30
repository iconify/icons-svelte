<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tqhe4cc4e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tqhe4cc4e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:umbraco-logo" {...props}></Icon>
