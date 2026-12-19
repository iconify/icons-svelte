<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m39226dvf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m39226dvf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-cardinal" {...props}></Icon>
