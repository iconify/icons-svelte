<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a_4b0bbwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a_4b0bbwu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-arrow-horiz" {...props}></Icon>
