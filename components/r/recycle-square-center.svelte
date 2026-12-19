<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wogvk7cyl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wogvk7cyl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:recycle-square-center" {...props}></Icon>
