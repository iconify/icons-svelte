<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gme9axqnn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gme9axqnn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bell-minus-corner" {...props}></Icon>
