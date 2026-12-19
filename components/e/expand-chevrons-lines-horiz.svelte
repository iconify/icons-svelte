<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pg2vahfrt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pg2vahfrt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-chevrons-lines-horiz" {...props}></Icon>
