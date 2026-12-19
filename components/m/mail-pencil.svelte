<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yd4h23mea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yd4h23mea"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-pencil" {...props}></Icon>
