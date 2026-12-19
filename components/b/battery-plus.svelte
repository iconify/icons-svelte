<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gu9gybb7b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gu9gybb7b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-plus" {...props}></Icon>
