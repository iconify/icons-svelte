<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gl3k-w1lv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gl3k-w1lv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-chamfer-rectangle-left" {...props}></Icon>
