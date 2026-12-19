<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j4la4usek.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j4la4usek"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:opacity" {...props}></Icon>
