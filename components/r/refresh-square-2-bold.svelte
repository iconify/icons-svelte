<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qxbcu0sau.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qxbcu0sau"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:refresh-square-2-bold" {...props}></Icon>
