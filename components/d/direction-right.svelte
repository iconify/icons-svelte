<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h-5u9026m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h-5u9026m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:direction-right" {...props}></Icon>
