<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kh2gyu8-q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kh2gyu8-q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:format-square-bold" {...props}></Icon>
