<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gk9j_1utu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gk9j_1utu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:padding-horiz" {...props}></Icon>
