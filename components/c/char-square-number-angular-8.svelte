<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/whwgj7bnh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="whwgj7bnh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-number-angular-8" {...props}></Icon>
