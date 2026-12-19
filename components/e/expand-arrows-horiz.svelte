<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z77adlbwh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z77adlbwh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-arrows-horiz" {...props}></Icon>
