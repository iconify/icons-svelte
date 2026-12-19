<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gqj24dfxy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gqj24dfxy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-n" {...props}></Icon>
