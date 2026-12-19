<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hmga3l1ow.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hmga3l1ow"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:trush-square-bold" {...props}></Icon>
