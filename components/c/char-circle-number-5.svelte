<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ezpwqob7g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ezpwqob7g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-5" {...props}></Icon>
