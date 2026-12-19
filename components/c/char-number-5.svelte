<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/so_c6_boq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="so_c6_boq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-number-5" {...props}></Icon>
