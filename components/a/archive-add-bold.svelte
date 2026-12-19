<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yom_tzbxy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yom_tzbxy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:archive-add-bold" {...props}></Icon>
