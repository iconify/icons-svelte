<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c1x2nki1b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c1x2nki1b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-4" {...props}></Icon>
