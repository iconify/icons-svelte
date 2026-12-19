<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zj71c3bbr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zj71c3bbr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-back-slash" {...props}></Icon>
