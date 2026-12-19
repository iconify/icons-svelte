<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bb_t7-yfz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bb_t7-yfz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mug-2" {...props}></Icon>
