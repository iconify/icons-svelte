<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h_livq5kh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h_livq5kh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:key-off" {...props}></Icon>
