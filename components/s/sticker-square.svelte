<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z5_09f8_t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z5_09f8_t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sticker-square" {...props}></Icon>
