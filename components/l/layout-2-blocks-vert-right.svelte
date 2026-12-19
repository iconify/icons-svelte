<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z6tezkbcj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z6tezkbcj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-2-blocks-vert-right" {...props}></Icon>
