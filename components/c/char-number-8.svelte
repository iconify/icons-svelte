<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lrge87usc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lrge87usc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-number-8" {...props}></Icon>
